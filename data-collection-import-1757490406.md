# 数据采集与导入系统 - 数据库建库建表脚本

## 概述

本文档提供了数据采集与导入系统在内网环境下运行所需的完整MySQL数据库建库建表脚本，包括数据库创建、表结构定义、索引配置、初始化数据等。

## 数据库创建脚本

### 1. 创建数据库

```sql
-- 创建数据库
CREATE DATABASE IF NOT EXISTS `flight_data_collection` 
DEFAULT CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci
COMMENT '航班数据采集系统数据库';

-- 使用数据库
USE `flight_data_collection`;
```

### 2. 创建数据库用户（可选）

```sql
-- 创建专用数据库用户
CREATE USER IF NOT EXISTS 'flight_collector'@'localhost' IDENTIFIED BY 'FlightData2024!';
CREATE USER IF NOT EXISTS 'flight_collector'@'%' IDENTIFIED BY 'FlightData2024!';

-- 授权
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, INDEX, ALTER ON `flight_data_collection`.* TO 'flight_collector'@'localhost';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, INDEX, ALTER ON `flight_data_collection`.* TO 'flight_collector'@'%';

-- 刷新权限
FLUSH PRIVILEGES;
```

## 数据表创建脚本

### 1. 机场信息表 (airports)

```sql
-- 机场信息表
DROP TABLE IF EXISTS `airports`;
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
  KEY `idx_region` (`region`),
  KEY `idx_is_major` (`is_major`),
  KEY `idx_is_active` (`is_active`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='机场信息表';
```

### 2. 航班乘客信息表 (flight_passengers)

```sql
-- 航班乘客信息表
DROP TABLE IF EXISTS `flight_passengers`;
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
  KEY `idx_created_at` (`created_at`),
  KEY `idx_chinese_name` (`chinese_name`),
  KEY `idx_company` (`company`),
  KEY `idx_data_source` (`data_source`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='航班乘客信息表';
```

### 3. 数据采集记录表 (collection_logs)

```sql
-- 数据采集记录表
DROP TABLE IF EXISTS `collection_logs`;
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
  KEY `idx_created_at` (`created_at`),
  KEY `idx_batch_id` (`batch_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='数据采集记录表';
```

### 4. 失败页面记录表 (failed_pages)

```sql
-- 失败页面记录表
DROP TABLE IF EXISTS `failed_pages`;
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
  KEY `idx_created_at` (`created_at`),
  KEY `idx_error_type` (`error_type`),
  KEY `idx_page_number` (`page_number`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='失败页面记录表';
```

### 5. 数据质量统计表 (data_quality_stats)

```sql
-- 数据质量统计表
DROP TABLE IF EXISTS `data_quality_stats`;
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
  `quality_score` decimal(5,2) DEFAULT 0.00 COMMENT '数据质量得分(0-100)',
  `check_time` timestamp DEFAULT CURRENT_TIMESTAMP COMMENT '检查时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_batch_airport_quality` (`batch_id`, `airport_code`),
  KEY `idx_airport_code` (`airport_code`),
  KEY `idx_quality_score` (`quality_score`),
  KEY `idx_check_time` (`check_time`),
  KEY `idx_batch_id` (`batch_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='数据质量统计表';
```

### 6. 系统配置表 (system_config)

```sql
-- 系统配置表
DROP TABLE IF EXISTS `system_config`;
CREATE TABLE `system_config` (
  `id` int NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `config_key` varchar(100) NOT NULL COMMENT '配置键',
  `config_value` text NOT NULL COMMENT '配置值',
  `config_type` varchar(20) DEFAULT 'STRING' COMMENT '配置类型: STRING, INTEGER, BOOLEAN, JSON',
  `description` varchar(200) DEFAULT NULL COMMENT '配置描述',
  `is_active` tinyint(1) DEFAULT 1 COMMENT '是否启用',
  `created_at` timestamp DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` timestamp DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_config_key` (`config_key`),
  KEY `idx_is_active` (`is_active`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='系统配置表';
```

## 初始化数据脚本

### 1. 机场基础数据

```sql
-- 插入机场基础数据
INSERT INTO `airports` (`airport_code`, `airport_name`, `city`, `province`, `region`, `is_major`) VALUES
-- 云南省机场
('KMG', '昆明长水国际机场', '昆明', '云南', '西南', 1),
('LUM', '德宏芒市机场', '芒市', '云南', '西南', 0),
('DLU', '大理机场', '大理', '云南', '西南', 0),
('LJG', '丽江三义机场', '丽江', '云南', '西南', 0),
('JHG', '西双版纳嘎洒机场', '景洪', '云南', '西南', 0),
('ZAT', '昭通机场', '昭通', '云南', '西南', 0),
('WNH', '文山普者黑机场', '文山', '云南', '西南', 0),
('BSD', '保山云瑞机场', '保山', '云南', '西南', 0),

-- 主要枢纽机场
('PEK', '北京首都国际机场', '北京', '北京', '华北', 1),
('PKX', '北京大兴国际机场', '北京', '北京', '华北', 1),
('SHA', '上海虹桥国际机场', '上海', '上海', '华东', 1),
('PVG', '上海浦东国际机场', '上海', '上海', '华东', 1),
('CAN', '广州白云国际机场', '广州', '广东', '华南', 1),
('SZX', '深圳宝安国际机场', '深圳', '广东', '华南', 1),
('CTU', '成都双流国际机场', '成都', '四川', '西南', 1),
('TFU', '成都天府国际机场', '成都', '四川', '西南', 1),
('WUH', '武汉天河国际机场', '武汉', '湖北', '华中', 1),
('XIY', '西安咸阳国际机场', '西安', '陕西', '西北', 1),

-- 其他重要城市机场
('TSN', '天津滨海国际机场', '天津', '天津', '华北', 1),
('NKG', '南京禄口国际机场', '南京', '江苏', '华东', 1),
('HGH', '杭州萧山国际机场', '杭州', '浙江', '华东', 1),
('FOC', '福州长乐国际机场', '福州', '福建', '华东', 0),
('XMN', '厦门高崎国际机场', '厦门', '福建', '华东', 1),
('CSX', '长沙黄花国际机场', '长沙', '湖南', '华中', 1),
('NNG', '南宁吴圩国际机场', '南宁', '广西', '华南', 0),
('HAK', '海口美兰国际机场', '海口', '海南', '华南', 0),
('SYX', '三亚凤凰国际机场', '三亚', '海南', '华南', 0),
('CKG', '重庆江北国际机场', '重庆', '重庆', '西南', 1),
('URC', '乌鲁木齐地窝堡国际机场', '乌鲁木齐', '新疆', '西北', 1),
('LHW', '兰州中川国际机场', '兰州', '甘肃', '西北', 0);
```

### 2. 系统配置数据

```sql
-- 插入系统配置数据
INSERT INTO `system_config` (`config_key`, `config_value`, `config_type`, `description`) VALUES
('api.base_url', 'http://68.64.74.20:8080', 'STRING', 'API基础URL'),
('api.endpoint', '/cloudSearchWeb/cloudIndexController/expertSearch.do', 'STRING', 'API接口端点'),
('api.timeout', '30', 'INTEGER', 'API请求超时时间(秒)'),
('api.max_retries', '3', 'INTEGER', 'API请求最大重试次数'),

('pagination.default_page_size', '100', 'INTEGER', '默认分页大小'),
('pagination.max_page_size', '500', 'INTEGER', '最大分页大小'),
('pagination.max_pages_per_request', '1000', 'INTEGER', '单次请求最大页数'),
('pagination.request_interval', '0.5', 'STRING', '请求间隔时间(秒)'),

('ticket_types.default', 'HK,HS,KK,RR,SS,TK,FS,GK,IS,LK,PK', 'STRING', '默认票务类型'),
('ticket_types.economy', 'HK,HS,KK', 'STRING', '经济舱票务类型'),
('ticket_types.business', 'RR,SS,TK', 'STRING', '商务舱票务类型'),
('ticket_types.first', 'FS,GK,IS', 'STRING', '头等舱票务类型'),

('data_retention.days', '90', 'INTEGER', '数据保留天数'),
('batch_size.import', '1000', 'INTEGER', '数据导入批次大小'),
('quality_threshold.minimum', '80.0', 'STRING', '数据质量最低阈值'),

('collection.default_airports', '["KMG","LUM","PEK","SHA","CAN"]', 'JSON', '默认采集机场列表'),
('collection.retry_failed_pages', 'true', 'BOOLEAN', '是否重试失败页面');
```

## 索引优化脚本

```sql
-- 为航班乘客表添加复合索引
ALTER TABLE `flight_passengers` 
ADD INDEX `idx_airport_date` (`take_off_code`, `operate_date`),
ADD INDEX `idx_flight_date` (`flight_no`, `operate_date`),
ADD INDEX `idx_batch_source` (`collection_batch`, `data_source`);

-- 为采集日志表添加复合索引  
ALTER TABLE `collection_logs`
ADD INDEX `idx_airport_date_status` (`airport_code`, `start_date`, `collection_status`),
ADD INDEX `idx_status_time` (`collection_status`, `created_at`);

-- 为失败页面表添加复合索引
ALTER TABLE `failed_pages`
ADD INDEX `idx_batch_resolved` (`batch_id`, `is_resolved`),
ADD INDEX `idx_airport_error` (`airport_code`, `error_type`);
```

## 数据库维护脚本

### 1. 定期清理脚本

```sql
-- 清理90天前的采集日志（保留重要状态记录）
DELIMITER $$
CREATE PROCEDURE CleanOldCollectionLogs()
BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;
    
    START TRANSACTION;
    
    -- 删除90天前的成功采集日志
    DELETE FROM collection_logs 
    WHERE created_at < DATE_SUB(NOW(), INTERVAL 90 DAY) 
    AND collection_status = 'SUCCESS';
    
    -- 删除相关的失败页面记录
    DELETE fp FROM failed_pages fp
    LEFT JOIN collection_logs cl ON fp.batch_id = cl.batch_id
    WHERE cl.id IS NULL;
    
    -- 删除相关的数据质量统计
    DELETE dqs FROM data_quality_stats dqs
    LEFT JOIN collection_logs cl ON dqs.batch_id = cl.batch_id
    WHERE cl.id IS NULL;
    
    COMMIT;
END$$
DELIMITER ;
```

### 2. 数据统计视图

```sql
-- 创建数据统计视图
CREATE VIEW `v_collection_summary` AS
SELECT 
    cl.airport_code,
    a.airport_name,
    a.city,
    COUNT(*) as total_collections,
    SUM(cl.total_records) as total_records,
    AVG(cl.duration_seconds) as avg_duration,
    SUM(CASE WHEN cl.collection_status = 'SUCCESS' THEN 1 ELSE 0 END) as success_count,
    SUM(CASE WHEN cl.collection_status = 'FAILED' THEN 1 ELSE 0 END) as failed_count,
    MAX(cl.created_at) as last_collection_time
FROM collection_logs cl
LEFT JOIN airports a ON cl.airport_code = a.airport_code
WHERE cl.created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY cl.airport_code, a.airport_name, a.city;

-- 创建数据质量监控视图
CREATE VIEW `v_data_quality_monitor` AS
SELECT 
    dqs.airport_code,
    a.airport_name,
    AVG(dqs.quality_score) as avg_quality_score,
    SUM(dqs.total_records) as total_records,
    SUM(dqs.invalid_records) as total_invalid,
    SUM(dqs.duplicate_records) as total_duplicates,
    COUNT(*) as quality_checks,
    MAX(dqs.check_time) as last_check_time
FROM data_quality_stats dqs
LEFT JOIN airports a ON dqs.airport_code = a.airport_code
WHERE dqs.check_time >= DATE_SUB(NOW(), INTERVAL 7 DAY)
GROUP BY dqs.airport_code, a.airport_name;
```

## 执行说明

### 1. 执行顺序

1. 首先执行数据库创建脚本
2. 然后按顺序创建各个数据表
3. 插入初始化数据
4. 创建索引优化
5. 创建维护脚本和视图

### 2. 权限设置

确保执行脚本的MySQL用户具有以下权限：
- CREATE DATABASE
- CREATE TABLE  
- CREATE INDEX
- INSERT, UPDATE, DELETE
- CREATE VIEW
- CREATE ROUTINE

### 3. 配置检查

执行完成后，可以通过以下SQL检查配置：

```sql
-- 检查表是否创建成功
SHOW TABLES;

-- 检查机场数据是否插入成功
SELECT airport_code, airport_name, city FROM airports WHERE is_major = 1;

-- 检查系统配置是否正常
SELECT config_key, config_value FROM system_config WHERE is_active = 1;
```