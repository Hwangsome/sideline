# 详细PRD：数据模型与接口草案

## 1. 数据实体
### 1.1 菜谱域
- recipe：id、name、category、version、status、pot_scope、created_by、created_at。
- recipe_flavor：id、recipe_id、flavor_name、override_params。
- recipe_step：id、recipe_id、step_no、action_type、duration_ms、heat_level、material_ref、target_weight_g。

### 1.2 设备域
- device：id、sn、model_id、merchant_id、city_id、status、last_heartbeat_at。
- device_model：id、name、hardware_rev、firmware_rev。
- device_runtime_log：id、device_id、recipe_id、step_no、event_type、payload、occurred_at。

### 1.3 调料域
- material_box：id、device_id、box_code、medium_type、pot_binding、enabled。
- material_refill_log：id、device_id、box_id、operation_type(refill/replace/clean)、batch_no、operator、occurred_at。
- material_compensation：id、device_id、box_id、pot_side、tube_length_cm、void_volume_ml、effective_once。

### 1.4 运维与告警域
- maintenance_plan：id、device_id、cycle_days、next_due_at、remind_scope。
- maintenance_order：id、plan_id、device_id、status、executor、executed_at、photo_urls。
- alarm_event：id、device_id、alarm_code、alarm_level、status、occurred_at、recovered_at。

## 2. 关键状态机
### 2.1 菜谱发布状态
- draft -> reviewed -> published -> deprecated -> archived

### 2.2 工单状态
- pending -> in_progress -> completed -> archived

### 2.3 告警状态
- new -> acknowledged -> processing -> recovered -> closed

## 3. API 草案
### API-001 菜谱发布
- `POST /api/admin/recipes`
- `POST /api/admin/recipes/{id}/publish`
- `POST /api/admin/recipes/{id}/rollback`

### API-002 设备与配置
- `GET /api/admin/devices`
- `POST /api/admin/devices`
- `POST /api/admin/devices/{id}/material-boxes`

### API-003 执行与日志
- `POST /api/device/{id}/execute`
- `GET /api/admin/devices/{id}/runtime-logs`

### API-004 运维与告警
- `POST /api/admin/maintenance/plans`
- `POST /api/admin/maintenance/orders/{id}/complete`
- `GET /api/admin/alarms`
- `POST /api/admin/alarms/{id}/ack`

### API-005 小程序
- `POST /api/mp/login`
- `GET /api/mp/bills`
- `GET /api/mp/bills/{id}`
- `POST /api/mp/recipes/upload`

## 4. 字段约束
- 所有时间字段使用 UTC 存储，展示按本地时区。
- 金额字段使用分为单位。
- 重量字段统一克（g），体积统一毫升（ml）。

## 5. 审计要求
- 关键操作（发布、启停、告警确认、工单完成）必须记录操作者与IP。
