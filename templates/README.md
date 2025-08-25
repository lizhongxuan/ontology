# Templates 目录使用说明

本目录包含系统使用的各种实体模板文件，用于标准化本体生成过程。

## 模板文件说明

### entity_template.json - 通用实体模板
基础实体模板，包含所有实体类型的共同字段：
- 基本标识信息 (entity_type, entity_id, title)
- 时间和来源信息 (timestamp, source)
- 影响评估 (impact_level, market_impact)
- 元数据 (metadata, keywords, classification)

### news_event_template.json - 新闻事件模板
专用于新闻事件的详细模板：
- 事件特有字段 (event_details, urgency, geographic_scope)
- 市场影响细化 (time_horizon, magnitude)
- 分析师备注 (analyst_notes)

### policy_template.json - 政策实体模板
专用于政策信息的模板：
- 政策详情 (policy_type, issuing_authority, legal_status)
- 实施信息 (implementation_date, effective_period)
- 经济指标影响 (expected_gdp_impact, inflation_impact)
- 政策解读 (analyst_interpretation)

### stock_template.json - 股票实体模板
专用于股票信息的模板：
- 基本股票信息 (stock_code, exchange, market_cap)
- 财务指标 (pe_ratio, pb_ratio, roe, revenue_growth)
- 技术分析 (trend, support_level, resistance_level)
- 机构数据 (analyst_coverage, institutional_holdings)

### industry_template.json - 行业实体模板
专用于行业分析的模板：
- 行业基础信息 (industry_code, market_size, growth_rate)
- 绩效指标 (sector_pe, roe_average, revenue_growth_yoy)
- 关键驱动因素 (policy_support, technological_advancement)
- 竞争格局 (market_leaders, competitive_intensity)

## 模板使用原则

### 字段一致性
- 所有模板继承通用实体模板的基础结构
- 时间格式统一使用 "YYYY-MM-DD HH:MM:SS"
- 数值字段使用一致的单位和精度

### 扩展性设计
- 支持根据需要添加新的字段
- 保持向后兼容性
- 模块化设计便于维护

### 数据质量标准
- 必填字段明确标注
- 数值范围和格式规范
- 枚举值清单定义

## 模板更新机制

### 版本控制
- 模板修改需记录版本号
- 保持历史版本备份
- 提供迁移脚本支持

### 影响评估
- 评估模板变更对现有数据的影响
- 测试新模板的兼容性
- 更新相关文档和说明

### 质量验证
- 模板语法正确性检查
- 字段逻辑一致性验证
- 实际数据生成测试

## 自定义模板指南

如需创建新的实体类型模板：

1. **继承基础结构**: 从 entity_template.json 开始
2. **添加专有字段**: 根据实体特征添加特有字段
3. **定义约束规则**: 明确字段类型、范围、格式要求
4. **提供示例数据**: 包含完整的示例填充数据
5. **更新文档**: 完善使用说明和字段解释

## 最佳实践

- 保持模板结构清晰简洁
- 使用有意义的字段名称
- 提供详细的注释说明
- 考虑国际化和本地化需求
- 定期审查和优化模板结构