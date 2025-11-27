

> Mục tiêu: có thể tra cứu **mọi quan hệ** giữa 97 bảng, xuất **ERD**, sinh **Data Dictionary**, và dùng ngay cho AI/dev khi viết JOIN.

## 1) Toàn bộ Foreign Keys (edge list cho ERD)

`-- TẤT CẢ QUAN HỆ FK Ở DB HIỆN TẠI SELECT     fk.name                       AS fk_name,     SCHEMA_NAME(tp.schema_id)     AS parent_schema,     tp.name                       AS parent_table,     cp.name                       AS parent_column,     SCHEMA_NAME(tr.schema_id)     AS referenced_schema,     tr.name                       AS referenced_table,     cr.name                       AS referenced_column FROM sys.foreign_keys fk JOIN sys.foreign_key_columns fkc ON fkc.constraint_object_id = fk.object_id JOIN sys.tables tp               ON tp.object_id = fkc.parent_object_id JOIN sys.columns cp              ON cp.object_id = fkc.parent_object_id  AND cp.column_id = fkc.parent_column_id JOIN sys.tables tr               ON tr.object_id = fkc.referenced_object_id JOIN sys.columns cr              ON cr.object_id = fkc.referenced_object_id AND cr.column_id = fkc.referenced_column_id ORDER BY parent_schema, parent_table, fk.name, fkc.constraint_column_id;`

---

## 2) Data Dictionary (mọi cột của 97 bảng, có PK/FK)

`-- DATA DICTIONARY CHO TOÀN BỘ BẢNG ;WITH pk AS (   SELECT ic.object_id, ic.column_id   FROM sys.indexes i   JOIN sys.index_columns ic ON ic.object_id = i.object_id AND ic.index_id = i.index_id   WHERE i.is_primary_key = 1 ), fk AS (   SELECT fkc.parent_object_id AS object_id, fkc.parent_column_id AS column_id   FROM sys.foreign_key_columns fkc ) SELECT   s.name            AS schema_name,   t.name            AS table_name,   c.column_id       AS col_pos,   c.name            AS column_name,   TYPE_NAME(c.user_type_id)               AS data_type,   c.max_length,   c.precision,   c.scale,   c.is_nullable,   OBJECT_DEFINITION(c.default_object_id)  AS default_definition,   CASE WHEN EXISTS(SELECT 1 FROM pk WHERE pk.object_id=t.object_id AND pk.column_id=c.column_id) THEN 1 ELSE 0 END AS is_primary_key,   CASE WHEN EXISTS(SELECT 1 FROM fk WHERE fk.object_id=t.object_id AND fk.column_id=c.column_id) THEN 1 ELSE 0 END AS is_foreign_key FROM sys.tables t JOIN sys.schemas s ON s.schema_id = t.schema_id JOIN sys.columns c ON c.object_id = t.object_id ORDER BY s.name, t.name, c.column_id;`

---

## 3) Xuất Graphviz DOT để vẽ ERD

> Dán output vào [https://dreampuf.github.io/GraphvizOnline/](https://dreampuf.github.io/GraphvizOnline/) để xem sơ đồ (rankdir=LR; node=box).

`-- XUẤT GRAPHVIZ DOT – ERD TỔNG THỂ DECLARE @dot nvarchar(max) = N'digraph ERD { rankdir=LR; node [shape=box, fontsize=10]; ';  -- nodes (bảng) SELECT @dot = @dot + QUOTENAME(SCHEMA_NAME(t.schema_id) + '.' + t.name, '"') + ' ; ' FROM sys.tables t;  -- edges (FK) SELECT @dot = @dot + QUOTENAME(SCHEMA_NAME(tp.schema_id)+'.'+tp.name, '"') + ' -> ' +                       QUOTENAME(SCHEMA_NAME(tr.schema_id)+'.'+tr.name, '"') +                       ' [label="' + cp.name + '→' + cr.name + '"]; ' FROM sys.foreign_keys fk JOIN sys.foreign_key_columns fkc ON fkc.constraint_object_id = fk.object_id JOIN sys.tables tp               ON tp.object_id = fkc.parent_object_id JOIN sys.columns cp              ON cp.object_id = fkc.parent_object_id  AND cp.column_id = fkc.parent_column_id JOIN sys.tables tr               ON tr.object_id = fkc.referenced_object_id JOIN sys.columns cr              ON cr.object_id = fkc.referenced_object_id AND cr.column_id = fkc.referenced_column_id;  SET @dot = @dot + ' }'; SELECT @dot AS Graphviz_DOT;`

---

## 4) Zoom 1 bảng (lân cận 1-hop)

`-- XEM NHỮNG QUAN HỆ TRỰC TIẾP QUANH 1 BẢNG DECLARE @table sysname = N'issues';  -- đổi tên bảng cần zoom  ;WITH edges AS (   SELECT     parent_table = SCHEMA_NAME(tp.schema_id)+'.'+tp.name,     parent_col   = cp.name,     ref_table    = SCHEMA_NAME(tr.schema_id)+'.'+tr.name,     ref_col      = cr.name   FROM sys.foreign_keys fk   JOIN sys.foreign_key_columns fkc ON fkc.constraint_object_id = fk.object_id   JOIN sys.tables tp ON tp.object_id = fkc.parent_object_id   JOIN sys.columns cp ON cp.object_id = fkc.parent_object_id AND cp.column_id = fkc.parent_column_id   JOIN sys.tables tr ON tr.object_id = fkc.referenced_object_id   JOIN sys.columns cr ON cr.object_id = fkc.referenced_object_id AND cr.column_id = fkc.referenced_column_id ) SELECT * FROM edges WHERE parent_table = @table OR ref_table = @table ORDER BY parent_table, ref_table, parent_col;`

---

## 5) Khung quan hệ cốt lõi (AI-ready JOIN cheatsheet)

### 5.1 Issues & liên quan

- `issues(project_id → projects.id, tracker_id → trackers.id, status_id → issue_statuses.id, author_id → users.id, assigned_to_id → users.id, parent_id → issues.id)`
    
- `issue_relations(issue_from_id → issues.id, issue_to_id → issues.id)`
    
- `time_entries(issue_id → issues.id, user_id → users.id, project_id → projects.id)`
    

### 5.2 Journal & lịch sử

- `journals(journalized_type='Issue', journalized_id → issues.id, user_id → users.id)`
    
- `journal_details(journal_id → journals.id, prop_key, old_value, value)`
    

### 5.3 Đính kèm

- `attachments(container_type='Issue', container_id → issues.id, author_id → users.id)`
    

### 5.4 Custom fields (very important)

- `custom_values(customized_type='Issue', customized_id → issues.id, custom_field_id → custom_fields.id)`
    
    - Mọi custom field như: **Check_BBTNGP**, **Check_BBNT**, **Check_ATTT**, **CCR_Approved** đều lưu ở `custom_values` (map qua `custom_fields.name`).
        

### 5.5 DMSF (workflow phê duyệt tài liệu)

- `dmsf_folders(id) → dmsf_files(dmsf_folder_id)`
    
- `dmsf_files(id) → dmsf_file_revisions(dmsf_file_id)`
    
- `dmsf_file_revisions(id) → dmsf_workflow_step_assignments(dmsf_file_revision_id)`
    
- `dmsf_workflow_step_assignments(dmsf_workflow_step_id → dmsf_workflow_steps.id)`
    
- `dmsf_workflow_steps(dmsf_workflow_id → dmsf_workflows.id)`
    
- `dmsf_workflow_step_actions(dmsf_workflow_step_assignment_id → dmsf_workflow_step_assignments.id)`
    

### 5.6 Booking/Planning

- `resource_bookings(issue_id → issues.id, project_id → projects.id, author_id → users.id, assigned_to_id → users.id)`
    

---

## 6) Ví dụ đọc custom fields của một Issue

`DECLARE @IssueID INT = 49491;  SELECT   cv.customized_id      AS issue_id,   cf.name               AS custom_field,   cv.value              AS custom_value FROM custom_values cv JOIN custom_fields cf   ON cf.id = cv.custom_field_id WHERE cv.customized_type = 'Issue'   AND cv.customized_id   = @IssueID   AND cf.name IN (N'Check_BBTNGP', N'Check_BBNT', N'Check_ATTT', N'CCR_Approved') ORDER BY cf.name;`

---

## 7) Ví dụ “hồ sơ” một Issue — thông tin nền tảng

`DECLARE @IssueID INT = 49491;  SELECT   i.id,   i.subject,   i.description,   p.name         AS project,   t.name         AS tracker,   s.name         AS status,   au.firstname + N' ' + au.lastname AS author,   asg.firstname + N' ' + asg.lastname AS assigned_to,   i.created_on,   i.updated_on FROM issues i LEFT JOIN projects       p   ON p.id = i.project_id LEFT JOIN trackers       t   ON t.id = i.tracker_id LEFT JOIN issue_statuses s   ON s.id = i.status_id LEFT JOIN users          au  ON au.id = i.author_id LEFT JOIN users          asg ON asg.id = i.assigned_to_id WHERE i.id = @IssueID;`

---

## 8) Ghi chú sử dụng

- (1) **FK list** = “bản đồ JOIN” tổng thể
    
- (2) **Dictionary** = mọi cột/kiểu/PK/FK (AI có thể dựa vào để suy luận JOIN)
    
- (3) **Graphviz DOT** = render sơ đồ ERD trực quan
    
- (4) **Zoom 1 bảng** = xem nhanh lân cận một bảng
    
- (5) **Cheatsheet** = nhóm quan hệ quan trọng nhất của Redmine
    
- (6)(7) **Mẫu truy vấn** thường dùng (custom fields & info nền)
    

> Cần thêm bản “thu gọn theo module” (Issues, DMSF, Custom Fields…) hoặc xuất ra file? Em sẽ tách section theo yêu cầu.