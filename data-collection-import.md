# 数据采集与导入脚本设计文档

## 概述

本项目是一个内网环境下运行的数据采集与导入脚本，主要功能是从指定的API接口采集航班乘客数据，并提供数据导入功能。脚本需要处理动态参数、Cookie认证，并支持批量数据处理。

## 技术栈

- **开发语言**: Python 3.7+
- **HTTP客户端**: requests
- **数据处理**: pandas
- **配置管理**: configparser/yaml
- **日志记录**: logging
- **数据存储**: JSON/CSV/Excel
- **数据库**: MySQL 8.0+
- **数据库连接**: PyMySQL/mysql-connector-python
- **连接池**: DBUtils/SQLAlchemy
- **数据迁移**: Alembic(可选)

## 架构设计

### 系统架构图

```mermaid
graph TB
    A[配置文件] --> B[数据采集器]
    B --> C[HTTP客户端]
    C --> D[目标API服务器]
    D --> C
    C --> B
    B --> E[数据处理器]
    E --> F[数据验证器]
    F --> G[数据导出器]
    G --> H[本地存储]
    
    F --> M[MySQL数据库管理器]
    M --> N[MySQL数据库]
    N --> O[航班乘客表]
    N --> P[机场信息表]
    N --> Q[采集日志表]
    N --> R[数据质量表]
    
    I[日志系统] --> B
    I --> E
    I --> F
    I --> G
    I --> M
    
    J[任务调度器] --> B
    K[重试机制] --> C
```

### 核心组件

#### 1. 配置管理模块 (ConfigManager)

负责管理脚本的配置参数，包括：

- API接口配置
- 请求头模板
- 数据导出格式
- 重试策略
- 日志级别

**配置文件结构**:
```yaml
api:
  base_url: "http://68.64.74.20:8080"
  endpoint: "/cloudSearchWeb/cloudIndexController/expertSearch.do"
  timeout: 30
  max_retries: 3

headers:
  Host: "68.64.74.20:8080"
  Connection: "keep-alive"
  Accept: "application/json, text/javascript, */*; q=0.01"
  Origin: "http://68.64.74.20:8080"
  X-Requested-With: "XMLHttpRequest"
  User-Agent: "Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/71.0.3578.98 Safari/537.36"
  Content-Type: "application/x-www-form-urlencoded"
  Accept-Encoding: "gzip, deflate"
  Accept-Language: "zh-CN,zh;q=0.9"

# 分页采集配置
pagination:
  default_page_size: 100
  max_page_size: 500
  max_pages_per_request: 1000
  request_interval: 0.5  # 秒
  retry_failed_pages: true
  
# 机场代码配置
airports:
  # 主要城市机场
  major_airports:
    KMG:
      name: "昆明长水国际机场"
      city: "昆明"
      province: "云南"
      region: "西南"
    LUM:
      name: "德宏芒市机场"
      city: "芒市"
      province: "云南"
      region: "西南"
    PEK:
      name: "北京首都国际机场"
      city: "北京"
      province: "北京"
      region: "华北"
    SHA:
      name: "上海虹桥国际机场"
      city: "上海"
      province: "上海"
      region: "华东"
    CAN:
      name: "广州白云国际机场"
      city: "广州"
      province: "广东"
      region: "华南"
  
  # 默认采集机场列表
  default_collection_airports:
    - "KMG"
    - "LUM"
    - "PEK"
    - "SHA"
    - "CAN"
  
  # 票务类型配置
  ticket_types:
    default: "HK,HS,KK,RR,SS,TK,FS,GK,IS,LK,PK"
    economy: "HK,HS,KK"
    business: "RR,SS,TK"
    first: "FS,GK,IS"
    special: "LK,PK"

export:
  formats: ["json", "csv", "excel"]
  output_dir: "./output"
  filename_pattern: "flight_data_{timestamp}"
```

#### 2. HTTP客户端模块 (HttpClient)

**功能特性**:
- Cookie会话管理
- 自动重试机制
- 请求超时处理
- 响应状态码验证

**接口设计**:
```python
class HttpClient:
    def set_cookie(self, cookie: str)
    def post_request(self, params: dict) -> dict
    def get_request(self, url: str) -> dict
    def handle_response(self, response) -> dict
```

#### 3. 数据采集器 (DataCollector)

**核心功能**:
- 构建动态POST参数
- 分页数据采集
- 数据去重处理
- 异常处理和重试
- 机场配置管理
- 采集进度监控

**分页采集策略**:
```python
class DataCollector:
    def __init__(self, config: dict, airport_config: AirportConfig):
        self.config = config
        self.airport_config = airport_config
        self.http_client = HttpClient()
        self.collected_data = []
        self.failed_pages = []
        
    def collect_by_airport_and_date(self, airport_code: str, 
                                   start_date: str, end_date: str,
                                   ticket_types: str = None) -> dict:
        """按机场和日期范围采集数据"""
        
        # 验证机场代码
        if not self.airport_config.validate_airport_code(airport_code):
            raise ValueError(f"无效的机场代码: {airport_code}")
        
        # 设置默认票务类型
        if not ticket_types:
            ticket_types = self.config['airports']['ticket_types']['default']
        
        collection_params = {
            'down_code': airport_code,
            'up_time': f"{start_date} 00:00:01",
            'down_time': f"{end_date} 00:00:01",
            'ticket_type': ticket_types
        }
        
        return self._collect_paginated_data(collection_params)
    
    def collect_multiple_airports(self, airport_codes: List[str], 
                                start_date: str, end_date: str) -> dict:
        """多机场批量采集"""
        
        all_results = {
            'total_records': 0,
            'airports_data': {},
            'failed_airports': [],
            'collection_summary': {}
        }
        
        for airport_code in airport_codes:
            try:
                airport_info = self.airport_config.get_airport_by_code(airport_code)
                logger.info(f"开始采集机场: {airport_code} - {airport_info.get('name', 'Unknown')}")
                
                result = self.collect_by_airport_and_date(
                    airport_code, start_date, end_date
                )
                
                all_results['airports_data'][airport_code] = result
                all_results['total_records'] += result['total_records']
                
                # 统计信息
                all_results['collection_summary'][airport_code] = {
                    'records': result['total_records'],
                    'pages': result['total_pages'],
                    'status': 'success',
                    'airport_name': airport_info.get('name', 'Unknown')
                }
                
                logger.info(f"机场 {airport_code} 采集完成: {result['total_records']} 条记录")
                
            except Exception as e:
                logger.error(f"机场 {airport_code} 采集失败: {str(e)}")
                all_results['failed_airports'].append({
                    'airport_code': airport_code,
                    'error': str(e)
                })
                
        return all_results
    
    def _collect_paginated_data(self, base_params: dict) -> dict:
        """执行分页数据采集"""
        
        pagination_config = self.config['pagination']
        page_size = pagination_config['default_page_size']
        max_pages = pagination_config.get('max_pages_per_request')
        request_interval = pagination_config.get('request_interval', 0.5)
        
        current_page = 1
        total_records = 0
        all_data = []
        failed_pages = []
        
        while True:
            try:
                # 构建 POST 请求数据
                post_data = self._build_post_data(
                    page=current_page,
                    rows=page_size,
                    **base_params
                )
                
                logger.info(f"采集第 {current_page} 页数据...")
                
                # 发送请求
                response = self.http_client.post_request(post_data)
                page_data = response.get('data', [])
                
                # 检查是否有数据
                if not page_data or len(page_data) == 0:
                    logger.info(f"第 {current_page} 页无数据，采集结束")
                    break
                
                # 数据预处理和验证
                validated_data = self._validate_page_data(page_data)
                all_data.extend(validated_data)
                total_records += len(validated_data)
                
                logger.info(f"第 {current_page} 页采集成功: {len(validated_data)} 条记录")
                
                # 检查是否达到最大页数限制
                if max_pages and current_page >= max_pages:
                    logger.warning(f"达到最大页数限制: {max_pages}")
                    break
                
                # 检查是否为最后一页
                if len(page_data) < page_size:
                    logger.info(f"最后一页数据采集完成")
                    break
                
                current_page += 1
                
                # 请求间隔
                if request_interval > 0:
                    time.sleep(request_interval)
                    
            except Exception as e:
                logger.error(f"第 {current_page} 页采集失败: {str(e)}")
                failed_pages.append({
                    'page': current_page,
                    'error': str(e),
                    'timestamp': datetime.now().isoformat()
                })
                
                # 决定是否继续采集
                if self._should_continue_after_error(e):
                    current_page += 1
                    time.sleep(request_interval * 2)  # 失败后加长等待时间
                else:
                    break
        
        return {
            'data': all_data,
            'total_records': total_records,
            'total_pages': current_page - 1,
            'failed_pages': failed_pages,
            'collection_params': base_params,
            'timestamp': datetime.now().isoformat()
        }
    
    def _build_post_data(self, page: int, rows: int, down_code: str,
                        up_time: str, down_time: str, ticket_type: str) -> str:
        """构建 POST 请求数据"""
        
        params = {
            "downCode": down_code,
            "upTime": up_time,
            "downTime": down_time,
            "ticketType": ticket_type
        }
        
        json_params = json.dumps(params, separators=(',', ':'), ensure_ascii=False)
        encoded_params = urllib.parse.quote(json_params)
        
        return f"page={page}&rows={rows}&params={encoded_params}"
    
    def _validate_page_data(self, page_data: List[dict]) -> List[dict]:
        """验证和清洗页面数据"""
        
        validated_data = []
        for record in page_data:
            try:
                # 基本字段验证
                if self._is_valid_record(record):
                    validated_data.append(record)
                else:
                    logger.warning(f"无效记录已跳过: {record.get('passengerId', 'Unknown')}")
            except Exception as e:
                logger.error(f"记录验证失败: {str(e)}")
        
        return validated_data
    
    def _is_valid_record(self, record: dict) -> bool:
        """验证单条记录的有效性"""
        
        required_fields = ['passengerId', 'CName', 'fligthNo', 'cardNo']
        
        for field in required_fields:
            if not record.get(field):
                return False
        
        # 身份证号验证
        card_no = record.get('cardNo', '')
        if len(card_no) != 18:
            return False
            
        return True
    
    def _should_continue_after_error(self, error: Exception) -> bool:
        """判断错误后是否继续采集"""
        
        # 网络错误可以继续，认证错误则停止
        if isinstance(error, (NetworkError, requests.Timeout)):
            return True
        elif isinstance(error, AuthenticationError):
            return False
        else:
            return True  # 其他错误默认继续
```

**POST参数构建**:
```python
def build_post_params(self, page: int, rows: int, down_code: str, 
                     up_time: str, down_time: str, ticket_type: str) -> str:
    params = {
        "downCode": down_code,
        "upTime": up_time,
        "downTime": down_time,
        "ticketType": ticket_type
    }
    json_params = json.dumps(params, separators=(',', ':'))
    return f"page={page}&rows={rows}&params={urllib.parse.quote(json_params)}"
```

**分页采集机制**:
```python
class PaginationCollector:
    def __init__(self, page_size: int = 100, max_pages: int = None):
        self.page_size = page_size
        self.max_pages = max_pages
        self.current_page = 1
        self.total_records = 0
        self.collected_data = []
    
    def collect_all_pages(self, base_params: dict) -> List[dict]:
        """采集所有分页数据"""
        while True:
            page_data = self.collect_single_page(self.current_page, base_params)
            
            if not page_data or len(page_data) == 0:
                break
                
            self.collected_data.extend(page_data)
            self.total_records += len(page_data)
            
            # 检查是否达到最大页数限制
            if self.max_pages and self.current_page >= self.max_pages:
                break
                
            # 检查是否为最后一页
            if len(page_data) < self.page_size:
                break
                
            self.current_page += 1
            time.sleep(0.5)  # 避免请求过于频繁
            
        return self.collected_data
    
    def collect_single_page(self, page: int, base_params: dict) -> List[dict]:
        """采集单页数据"""
        post_data = self.build_post_params(
            page=page,
            rows=self.page_size,
            **base_params
        )
        
        response = self.http_client.post_request(post_data)
        return response.get('data', [])
```

**机场配置管理**:
```python
class AirportConfig:
    def __init__(self, config_file: str = "airports.yaml"):
        self.airports = self.load_airport_config(config_file)
    
    def get_airport_by_code(self, code: str) -> dict:
        return self.airports.get(code, {})
    
    def get_all_airport_codes(self) -> List[str]:
        return list(self.airports.keys())
    
    def validate_airport_code(self, code: str) -> bool:
        return code in self.airports
```

#### 4. 数据处理器 (DataProcessor)

**数据处理流程**:

```mermaid
flowchart LR
    A[原始JSON数据] --> B[数据解析]
    B --> C[字段映射]
    C --> D[数据类型转换]
    D --> E[数据清洗]
    E --> F[数据验证]
    F --> G[处理后数据]
```

**字段映射表**:
| 原始字段 | 中文含义 | 数据类型 | 验证规则 |
|---------|----------|----------|----------|
| EName | 英文姓名 | String | 非空 |
| CName | 中文姓名 | String | 非空 |
| cardNo | 身份证号 | String | 18位数字或X |
| fligthNo | 航班号 | String | 航班格式验证 |
| takeOffTime | 起飞时间 | Time | HH:MM:SS格式 |
| arriveTime | 到达时间 | Time | HH:MM:SS格式 |
| OPERATEDATE | 操作日期 | Date | YYYYMMDD格式 |
| phone | 电话号码 | String | 可为空 |

#### 5. 数据验证器 (DataValidator)

**验证规则**:
- 必填字段检查
- 数据格式验证
- 逻辑一致性检查
- 重复数据检测

#### 6. 数据导出器 (DataExporter)

**支持格式**:
- JSON格式：保持原始数据结构
- CSV格式：适合数据分析
- Excel格式：支持多sheet和格式化

## 数据模型

### 航班乘客数据模型

```python
@dataclass
class PassengerInfo:
    passenger_id: str
    english_name: str
    chinese_name: str
    card_no: str
    card_type: str
    phone: Optional[str]
    flight_no: str
    flight_code: str
    company: str
    sub_class: str
    take_off_airport: str
    arrive_airport: str
    take_off_code: str
    arrive_code: str
    take_off_time: str
    arrive_time: str
    operate_date: str
    operate_time: str
    operate_stamp: str
    data_take_off: str
    ticket_state: str
    team_name: str
    team_identity: str
    person_liable: str
    liability: str
    proxy: str
    used_no: str
    pnr_ref: str
    vip_id: str
    fly_days: str
```

### MySQL数据库表结构设计

#### 1. 主数据表 - 航班乘客信息表 (flight_passengers)

```sql
CREATE TABLE `flight_passengers` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `passenger_id` varchar(50) NOT NULL COMMENT '乘客ID',
  `english_name` varchar(100) DEFAULT NULL COMMENT '英文姓名',
  `chinese_name` varchar(100) NOT NULL COMMENT '中文姓名',
  `card_no` varchar(18) NOT NULL COMMENT '身份证号',
  `card_type` varchar(10) DEFAULT 'I' COMMENT '证件类型',
  `phone` varchar(20) DEFAULT NULL COMMENT '电话号码',
  `flight_no` varchar(20) NOT NULL COMMENT '航班号',
  `flight_code` varchar(20) DEFAULT NULL COMMENT '航班代码',
  `company` varchar(10) NOT NULL COMMENT '航空公司代码',
  `sub_class` varchar(10) DEFAULT NULL COMMENT '舱位等级',
  `take_off_airport` varchar(50) NOT NULL COMMENT '起飞机场',
  `arrive_airport` varchar(50) NOT NULL COMMENT '到达机场',
  `take_off_code` varchar(10) NOT NULL COMMENT '起飞机场代码',
  `arrive_code` varchar(10) NOT NULL COMMENT '到达机场代码',
  `take_off_time` time NOT NULL COMMENT '起飞时间',
  `arrive_time` time NOT NULL COMMENT '到达时间',
  `operate_date` date NOT NULL COMMENT '操作日期',
  `operate_time` time DEFAULT NULL COMMENT '操作时间',
  `operate_stamp` bigint DEFAULT NULL COMMENT '操作时间戳',
  `data_take_off` date DEFAULT NULL COMMENT '实际起飞日期',
  `ticket_state` varchar(20) DEFAULT NULL COMMENT '票务状态',
  `team_name` varchar(100) DEFAULT NULL COMMENT '团队名称',
  `team_identity` varchar(10) DEFAULT 'N' COMMENT '团队标识',
  `person_liable` varchar(50) DEFAULT NULL COMMENT '责任人',
  `liability` varchar(50) DEFAULT NULL COMMENT '责任代码',
  `proxy` varchar(50) DEFAULT NULL COMMENT '代理',
  `used_no` varchar(50) DEFAULT NULL COMMENT '使用编号',
  `pnr_ref` varchar(20) DEFAULT NULL COMMENT 'PNR参考号',
  `vip_id` varchar(50) DEFAULT NULL COMMENT 'VIP标识',
  `fly_days` varchar(10) DEFAULT NULL COMMENT '飞行天数',
  `data_source` varchar(50) DEFAULT 'API' COMMENT '数据来源',
  `collection_batch` varchar(50) DEFAULT NULL COMMENT '采集批次号',
  `created_at` timestamp DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` timestamp DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_passenger_flight` (`passenger_id`, `flight_no`, `operate_date`),
  KEY `idx_card_no` (`card_no`),
  KEY `idx_flight_no` (`flight_no`),
  KEY `idx_operate_date` (`operate_date`),
  KEY `idx_take_off_code` (`take_off_code`),
  KEY `idx_arrive_code` (`arrive_code`),
  KEY `idx_collection_batch` (`collection_batch`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='航班乘客信息表';
```

#### 2. 机场信息表 (airports)

```sql
CREATE TABLE `airports` (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `airport_code` varchar(10) NOT NULL COMMENT '机场代码',
  `airport_name` varchar(100) NOT NULL COMMENT '机场名称',
  `city` varchar(50) NOT NULL COMMENT '所在城市',
  `province` varchar(50) NOT NULL COMMENT '所在省份',
  `region` varchar(20) NOT NULL COMMENT '所在地区',
  `is_major` tinyint(1) DEFAULT 0 COMMENT '是否为主要机场',
  `is_active` tinyint(1) DEFAULT 1 COMMENT '是否启用',
  `created_at` timestamp DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` timestamp DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_airport_code` (`airport_code`),
  KEY `idx_city` (`city`),
  KEY `idx_province` (`province`),
  KEY `idx_region` (`region`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='机场信息表';
```

#### 3. 数据采集记录表 (collection_logs)

```sql
CREATE TABLE `collection_logs` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `batch_id` varchar(50) NOT NULL COMMENT '采集批次ID',
  `airport_code` varchar(10) NOT NULL COMMENT '机场代码',
  `start_date` date NOT NULL COMMENT '采集开始日期',
  `end_date` date NOT NULL COMMENT '采集结束日期',
  `ticket_types` varchar(200) DEFAULT NULL COMMENT '票务类型',
  `total_pages` int DEFAULT 0 COMMENT '总页数',
  `total_records` int DEFAULT 0 COMMENT '总记录数',
  `success_pages` int DEFAULT 0 COMMENT '成功页数',
  `failed_pages` int DEFAULT 0 COMMENT '失败页数',
  `collection_status` varchar(20) DEFAULT 'RUNNING' COMMENT '采集状态: RUNNING, SUCCESS, FAILED, PARTIAL',
  `start_time` timestamp DEFAULT CURRENT_TIMESTAMP COMMENT '开始时间',
  `end_time` timestamp NULL DEFAULT NULL COMMENT '结束时间',
  `duration_seconds` int DEFAULT NULL COMMENT '持续时间(秒)',
  `error_message` text DEFAULT NULL COMMENT '错误信息',
  `collection_params` json DEFAULT NULL COMMENT '采集参数(JSON)',
  `created_at` timestamp DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_batch_airport` (`batch_id`, `airport_code`),
  KEY `idx_airport_code` (`airport_code`),
  KEY `idx_start_date` (`start_date`),
  KEY `idx_collection_status` (`collection_status`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='数据采集记录表';
```

#### 4. 失败页面记录表 (failed_pages)

```sql
CREATE TABLE `failed_pages` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `batch_id` varchar(50) NOT NULL COMMENT '采集批次ID',
  `airport_code` varchar(10) NOT NULL COMMENT '机场代码',
  `page_number` int NOT NULL COMMENT '页码',
  `error_type` varchar(50) DEFAULT NULL COMMENT '错误类型',
  `error_message` text DEFAULT NULL COMMENT '错误信息',
  `retry_count` int DEFAULT 0 COMMENT '重试次数',
  `last_retry_time` timestamp NULL DEFAULT NULL COMMENT '最后重试时间',
  `is_resolved` tinyint(1) DEFAULT 0 COMMENT '是否已解决',
  `request_params` json DEFAULT NULL COMMENT '请求参数(JSON)',
  `created_at` timestamp DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`id`),
  KEY `idx_batch_id` (`batch_id`),
  KEY `idx_airport_code` (`airport_code`),
  KEY `idx_is_resolved` (`is_resolved`),
  KEY `idx_created_at` (`created_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='失败页面记录表';
```

#### 5. 数据质量统计表 (data_quality_stats)

```sql
CREATE TABLE `data_quality_stats` (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `batch_id` varchar(50) NOT NULL COMMENT '采集批次ID',
  `airport_code` varchar(10) NOT NULL COMMENT '机场代码',
  `total_records` int DEFAULT 0 COMMENT '总记录数',
  `valid_records` int DEFAULT 0 COMMENT '有效记录数',
  `invalid_records` int DEFAULT 0 COMMENT '无效记录数',
  `duplicate_records` int DEFAULT 0 COMMENT '重复记录数',
  `missing_phone_count` int DEFAULT 0 COMMENT '缺失电话数量',
  `invalid_card_count` int DEFAULT 0 COMMENT '无效身份证数量',
  `quality_score` decimal(5,2) DEFAULT 0.00 COMMENT '数据质量得分',
  `check_time` timestamp DEFAULT CURRENT_TIMESTAMP COMMENT '检查时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_batch_airport_quality` (`batch_id`, `airport_code`),
  KEY `idx_airport_code` (`airport_code`),
  KEY `idx_quality_score` (`quality_score`),
  KEY `idx_check_time` (`check_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='数据质量统计表';
```

### 初始化数据脚本

#### 插入机场基础数据

```sql
-- 插入主要机场信息
INSERT INTO `airports` (`airport_code`, `airport_name`, `city`, `province`, `region`, `is_major`) VALUES
('KMG', '昆明长水国际机场', '昆明', '云南', '西南', 1),
('LUM', '德宏芒市机场', '芒市', '云南', '西南', 0),
('PEK', '北京首都国际机场', '北京', '北京', '华北', 1),
('SHA', '上海虹桥国际机场', '上海', '上海', '华东', 1),
('PVG', '上海浦东国际机场', '上海', '上海', '华东', 1),
('CAN', '广州白云国际机场', '广州', '广东', '华南', 1),
('SZX', '深圳宝安国际机场', '深圳', '广东', '华南', 1),
('CTU', '成都双流国际机场', '成都', '四川', '西南', 1),
('WUH', '武汉天河国际机场', '武汉', '湖北', '华中', 1),
('XIY', '西安咸阳国际机场', '西安', '陕西', '西北', 1);
```

### 数据库操作类设计

```python
class FlightDataManager:
    def __init__(self, db_config: dict):
        self.db_config = db_config
        self.connection_pool = self._create_connection_pool()
    
    def save_passengers_batch(self, passengers: List[dict], batch_id: str) -> int:
        """批量保存乘客数据"""
        
    def save_collection_log(self, log_data: dict) -> int:
        """保存采集日志"""
        
    def save_failed_pages(self, failed_pages: List[dict], batch_id: str) -> int:
        """保存失败页面记录"""
        
    def update_data_quality_stats(self, batch_id: str, airport_code: str, stats: dict) -> int:
        """更新数据质量统计"""
        
    def get_existing_records_count(self, airport_code: str, start_date: str, end_date: str) -> int:
        """获取已存在记录数量"""
        
    def cleanup_old_data(self, days_to_keep: int = 30) -> int:
        """清理旧数据"""
```

## 功能模块设计

### 1. 数据采集功能

**采集流程**:

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as 采集器
    participant AC as 机场配置管理器
    participant H as HTTP客户端
    participant A as API服务器
    
    U->>C: 设置采集参数(机场代码, 日期范围)
    C->>AC: 验证机场代码
    AC->>C: 返回机场信息
    C->>H: 配置Cookie和请求头
    
    loop 分页采集数据
        C->>C: 构建当前页POST请求
        C->>H: 发送分页请求
        H->>A: POST请求(page, rows, params)
        A->>H: 返回JSON数据
        H->>C: 解析响应
        C->>C: 数据验证和处理
        
        alt 有更多数据
            C->>C: page++, 继续采集
        else 数据采集完成
            C->>C: 结束当前机场采集
        end
    end
    
    C->>C: 数据聚合和统计
    C->>U: 返回采集结果
```

**分页采集策略流程**:

```mermaid
flowchart TD
    A[开始分页采集] --> B[初始化: page=1]
    B --> C[构建 POST 参数]
    C --> D[发送 HTTP 请求]
    D --> E{请求是否成功?}
    
    E -->|Yes| F[解析响应数据]
    E -->|No| G[记录失败页面]
    G --> H{是否继续采集?}
    H -->|Yes| I[page++]
    H -->|No| N[结束采集]
    
    F --> J{数据非空?}
    J -->|No| N
    J -->|Yes| K[数据验证和清洗]
    K --> L[保存到结果集合]
    L --> M{是否达到最大页数？}
    
    M -->|Yes| N
    M -->|No| O{当前页数据 < page_size?}
    O -->|Yes| N[最后一页，采集结束]
    O -->|No| P[等待间隔时间]
    P --> I
    I --> C
    
    N --> Q[返回采集结果]
```

**机场配置管理**:

```mermaid
classDiagram
    class AirportConfig {
        +dict airports
        +load_airport_config(file: str)
        +get_airport_by_code(code: str) dict
        +get_all_airport_codes() List[str]
        +validate_airport_code(code: str) bool
        +get_airports_by_region(region: str) List[dict]
        +get_major_airports() List[str]
    }
    
    class Airport {
        +str code
        +str name
        +str city
        +str province
        +str region
        +bool is_major
    }
    
    AirportConfig "1" --> "*" Airport : manages
```

**参数配置**:
- 机场代码（downCode）：支持单个或多个机场
- 时间范围（upTime, downTime）：支持自定义日期范围
- 票务类型（ticketType）：支持多种票务类型组合
- 分页参数（page, rows）：可配置页面大小和最大页数

**多机场采集策略**:
```python
# 示例使用
collector = DataCollector(config, airport_config)

# 单机场采集
result = collector.collect_by_airport_and_date(
    airport_code="KMG",
    start_date="2025-01-01",
    end_date="2025-01-02"
)

# 多机场批量采集
airports = ["KMG", "LUM", "PEK", "SHA", "CAN"]
results = collector.collect_multiple_airports(
    airport_codes=airports,
    start_date="2025-01-01",
    end_date="2025-01-07"
)

# 使用默认机场列表
default_airports = airport_config.get_major_airports()
results = collector.collect_multiple_airports(
    airport_codes=default_airports,
    start_date="2025-01-01",
    end_date="2025-01-07"
)
```

### 2. 数据导入功能

**导入流程**:

```mermaid
flowchart TD
    A[开始数据导入] --> B[文件格式检测]
    B --> C{文件类型}
    
    C -->|JSON| D[JSON数据解析]
    C -->|CSV| E[CSV数据解析]
    C -->|Excel| F[Excel数据解析]
    
    D --> G[数据结构验证]
    E --> G
    F --> G
    
    G --> H[字段映射和类型转换]
    H --> I[数据质量检查]
    I --> J[重复数据检测]
    
    J --> K[生成批次ID]
    K --> L[开始数据库事务]
    
    L --> M[批量插入MySQL]
    M --> N{插入结果}
    
    N -->|Success| O[更新采集日志]
    N -->|Failed| P[事务回滚]
    
    O --> Q[更新数据质量统计]
    Q --> R[提交事务]
    R --> S[导入完成]
    
    P --> T[记录错误日志]
    T --> U[导入失败]
```

**MySQL数据导入策略**:

```python
class MySQLDataImporter:
    def __init__(self, db_manager: FlightDataManager):
        self.db_manager = db_manager
        self.batch_size = 1000
        
    def import_from_json(self, json_file_path: str) -> dict:
        """从 JSON 文件导入数据"""
        
        try:
            # 加载 JSON 数据
            with open(json_file_path, 'r', encoding='utf-8') as f:
                data = json.load(f)
            
            if 'data' in data:
                passengers_data = data['data']
            else:
                passengers_data = data
            
            return self._process_and_save_data(passengers_data, 'JSON_IMPORT')
            
        except Exception as e:
            logger.error(f"JSON文件导入失败: {str(e)}")
            raise
    
    def import_from_csv(self, csv_file_path: str) -> dict:
        """从 CSV 文件导入数据"""
        
        try:
            # 使用 pandas 读取 CSV
            df = pd.read_csv(csv_file_path, encoding='utf-8')
            passengers_data = df.to_dict('records')
            
            return self._process_and_save_data(passengers_data, 'CSV_IMPORT')
            
        except Exception as e:
            logger.error(f"CSV文件导入失败: {str(e)}")
            raise
    
    def _process_and_save_data(self, passengers_data: List[dict], source_type: str) -> dict:
        """处理和保存数据到MySQL"""
        
        batch_id = self._generate_batch_id()
        total_records = len(passengers_data)
        valid_records = 0
        invalid_records = 0
        duplicate_records = 0
        
        try:
            # 开始数据库事务
            with self.db_manager.get_transaction() as transaction:
                
                # 记录导入开始
                collection_log = {
                    'batch_id': batch_id,
                    'airport_code': 'IMPORT',
                    'start_date': datetime.now().date(),
                    'end_date': datetime.now().date(),
                    'total_records': total_records,
                    'collection_status': 'RUNNING',
                    'start_time': datetime.now(),
                    'collection_params': {'source_type': source_type}
                }
                
                log_id = self.db_manager.save_collection_log(collection_log)
                
                # 分批处理数据
                for i in range(0, total_records, self.batch_size):
                    batch_data = passengers_data[i:i + self.batch_size]
                    
                    # 数据验证和清洗
                    processed_batch = []
                    for record in batch_data:
                        try:
                            cleaned_record = self._clean_and_validate_record(record)
                            if cleaned_record:
                                # 检查重复
                                if not self._is_duplicate_record(cleaned_record):
                                    cleaned_record['collection_batch'] = batch_id
                                    cleaned_record['data_source'] = source_type
                                    processed_batch.append(cleaned_record)
                                    valid_records += 1
                                else:
                                    duplicate_records += 1
                            else:
                                invalid_records += 1
                        except Exception as e:
                            logger.warning(f"记录处理失败: {str(e)}")
                            invalid_records += 1
                    
                    # 批量插入数据库
                    if processed_batch:
                        inserted_count = self.db_manager.save_passengers_batch(
                            processed_batch, batch_id
                        )
                        logger.info(f"批次 {i//self.batch_size + 1} 插入 {inserted_count} 条记录")
                
                # 更新采集日志
                self.db_manager.update_collection_log_status(
                    log_id, 'SUCCESS', {
                        'end_time': datetime.now(),
                        'total_records': total_records,
                        'success_records': valid_records,
                        'invalid_records': invalid_records,
                        'duplicate_records': duplicate_records
                    }
                )
                
                # 更新数据质量统计
                quality_stats = {
                    'total_records': total_records,
                    'valid_records': valid_records,
                    'invalid_records': invalid_records,
                    'duplicate_records': duplicate_records,
                    'quality_score': (valid_records / total_records * 100) if total_records > 0 else 0
                }
                
                self.db_manager.update_data_quality_stats(
                    batch_id, 'IMPORT', quality_stats
                )
                
                # 提交事务
                transaction.commit()
                
                logger.info(f"数据导入完成: 批次ID={batch_id}, 有效={valid_records}, 无效={invalid_records}, 重复={duplicate_records}")
                
                return {
                    'batch_id': batch_id,
                    'total_records': total_records,
                    'valid_records': valid_records,
                    'invalid_records': invalid_records,
                    'duplicate_records': duplicate_records,
                    'quality_score': quality_stats['quality_score'],
                    'status': 'SUCCESS'
                }
                
        except Exception as e:
            logger.error(f"数据导入失败: {str(e)}")
            # 更新失败状态
            try:
                self.db_manager.update_collection_log_status(
                    log_id, 'FAILED', {
                        'end_time': datetime.now(),
                        'error_message': str(e)
                    }
                )
            except:
                pass
            
            raise
    
    def _clean_and_validate_record(self, record: dict) -> dict:
        """清洗和验证单条记录"""
        
        # 字段映射
        field_mapping = {
            'EName': 'english_name',
            'CName': 'chinese_name',
            'cardNo': 'card_no',
            'cardType': 'card_type',
            'phone': 'phone',
            'fligthNo': 'flight_no',
            'fligthCode': 'flight_code',
            'company': 'company',
            'subClass': 'sub_class',
            'takeOffAirport': 'take_off_airport',
            'arriveAirport': 'arrive_airport',
            'takeOffCode': 'take_off_code',
            'arriveCode': 'arrive_code',
            'takeOffTime': 'take_off_time',
            'arriveTime': 'arrive_time',
            'OPERATEDATE': 'operate_date',
            'OPERATETIME': 'operate_time',
            'OPERATESTAMP': 'operate_stamp',
            'dataTakeOff': 'data_take_off',
            'ticketState': 'ticket_state',
            'teamName': 'team_name',
            'teamIdentity': 'team_identity',
            'personLiable': 'person_liable',
            'liabiltiy': 'liability',
            'proxy': 'proxy',
            'usedNo': 'used_no',
            'PNR_REF': 'pnr_ref',
            'vipId': 'vip_id',
            'flyDays': 'fly_days',
            'passengerId': 'passenger_id'
        }
        
        cleaned_record = {}
        
        # 字段映射和清洗
        for old_key, new_key in field_mapping.items():
            value = record.get(old_key)
            
            if value is not None:
                # 类型转换和清洗
                if new_key in ['take_off_time', 'arrive_time', 'operate_time']:
                    cleaned_record[new_key] = self._format_time(value)
                elif new_key in ['operate_date', 'data_take_off']:
                    cleaned_record[new_key] = self._format_date(value)
                elif new_key == 'operate_stamp':
                    cleaned_record[new_key] = self._format_timestamp(value)
                else:
                    cleaned_record[new_key] = str(value).strip() if value else None
        
        # 数据验证
        if not self._validate_required_fields(cleaned_record):
            return None
            
        return cleaned_record
    
    def _is_duplicate_record(self, record: dict) -> bool:
        """检查是否为重复记录"""
        
        return self.db_manager.check_duplicate_record(
            record['passenger_id'],
            record['flight_no'],
            record['operate_date']
        )
    
    def _generate_batch_id(self) -> str:
        """生成批次ID"""
        
        timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
        random_suffix = ''.join(random.choices(string.ascii_uppercase + string.digits, k=6))
        return f"IMPORT_{timestamp}_{random_suffix}"
```

**支持导入格式**:
- JSON文件：直接从 API 采集的原始数据
- CSV文件：适合数据分析和处理
- Excel文件：支持多 sheet 和格式化数据

**数据完整性保障**:
- 事务支持，失败时自动回滚
- 重复数据检测和处理
- 数据质量统计和报告
- 完整的导入日志记录

### 3. 任务调度功能

**调度策略**:
- 定时采集任务
- 增量数据更新
- 失败任务重试
- 任务状态监控

## 错误处理策略

### 异常类型定义

```python
class DataCollectionError(Exception):
    """数据采集异常基类"""
    pass

class NetworkError(DataCollectionError):
    """网络连接异常"""
    pass

class AuthenticationError(DataCollectionError):
    """认证失败异常"""
    pass

class DataValidationError(DataCollectionError):
    """数据验证异常"""
    pass
```

### 重试机制

| 异常类型 | 重试次数 | 重试间隔 | 处理策略 |
|----------|----------|----------|----------|
| 网络超时 | 3次 | 2秒递增 | 自动重试 |
| 服务器错误 | 2次 | 5秒固定 | 记录日志并重试 |
| 认证失败 | 1次 | 立即 | 更新Cookie后重试 |
| 数据格式错误 | 0次 | - | 记录错误并跳过 |

## 日志系统

### 日志级别配置

```python
LOGGING_CONFIG = {
    'version': 1,
    'formatters': {
        'detailed': {
            'format': '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
        }
    },
    'handlers': {
        'file': {
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': 'data_collector.log',
            'maxBytes': 10485760,  # 10MB
            'backupCount': 5
        },
        'console': {
            'class': 'logging.StreamHandler'
        }
    },
    'loggers': {
        'data_collector': {
            'level': 'INFO',
            'handlers': ['file', 'console']
        }
    }
}
```

### 监控指标

- 采集成功率
- 数据质量得分
- 处理耗时统计
- 错误类型分布

## 安全考虑

### 1. 数据安全
- 敏感信息脱敏处理
- 身份证号部分隐藏
- 电话号码中间位隐藏

### 2. 网络安全
- HTTPS传输加密
- Cookie安全存储
- 请求频率限制

### 3. 访问控制
- 配置文件权限控制
- 日志文件访问限制
- 输出目录权限设置

## 性能优化

### 1. 并发处理
- 多线程数据采集
- 异步I/O操作
- 连接池管理

### 2. 内存优化
- 分批处理大数据集
- 及时释放内存资源
- 使用生成器处理数据流

### 3. 缓存策略
- HTTP响应缓存
- 重复数据缓存
- 配置信息缓存

## 测试策略

### 单元测试
- HTTP客户端测试
- 数据处理逻辑测试
- 验证规则测试

### 集成测试
- 端到端数据流测试
- 异常场景测试
- 性能压力测试

### 模拟测试
- API服务器模拟
- 网络异常模拟
- 数据错误模拟