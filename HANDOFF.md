# 今天上工了吗 - Handoff 文档

## 1. 项目概述

**项目名称**: 今天上工了吗  
**项目类型**: JJC（江湖竞技场）对局调度/日历应用  
**技术栈**: 纯前端单文件应用（HTML + CSS + JavaScript）  
**数据存储**: localStorage  
**设计风格**: 参考 YoKi-Desktop 配色方案  
**目标平台**: 移动端优先，响应式设计

---

## 2. 设计规范

### 2.1 配色方案（来自 YoKi）

| 用途 | 颜色值 | 说明 |
|------|--------|------|
| 背景 | `#FAFBFC` | 主背景色 |
| 卡片/白色 | `#FFFFFF` | 组件背景 |
| 强调色 | `#9FB8C4` | 按钮、选中状态 |
| 文字主色 | `#2B2F35` | 主要文字 |
| 文字次色 | `#636974` | 次要文字 |
| 边框 | `#EAEDF2` | 分隔线、边框 |
| 灰色100 | `#F1F4F7` | 按钮背景 |
| 书籍色 | `#AABDCD` | 色块配色 |
| 电影色 | `#ADC9B9` | 色块配色、热力图基础色 |
| 动漫色 | `#C7BEB2` | 色块配色 |
| 剧集色 | `#B2B2C6` | 色块配色 |
| 综艺色 | `#C8B4B7` | 色块配色 |
| 红色 | `#C88B8B` | 删除按钮、周末日期 |

### 2.2 字体

```css
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

### 2.3 尺寸规范

| 元素 | 尺寸 |
|------|------|
| 应用最大宽度 | `600px` |
| 时间槽高度 | `80px` (SLOT_HEIGHT) |
| 时间栏宽度 | `42px` |
| 圆角 | `6px - 12px` |
| 标题字号 | `1.3rem` |
| 时间字号 | `0.9rem` |
| 色块字号 | `0.95rem` |

---

## 3. 功能列表

### 3.1 周视图
- 周一到周日日历网格
- 时间范围: 12:00 - 次日 01:00
- 预约色块显示（队友名、配置、战绩）
- 点击空白时段添加预约
- 点击色块查看详情/编辑/删除
- 上一周/下一周/回到本周导航

### 3.2 预约管理
- 添加预约：队友、配置、时间、备注、战绩
- 编辑预约：修改所有字段
- 删除预约：确认后删除
- 冲突检测：时间重叠时阻止保存
- 快捷标签：最近5个队友、最近5个配置

### 3.3 统计视图
- 月历热力图：场次深浅变化
- 使用绿色 `#ADC9B9` 不同透明度
- 点击日期跳转到周视图
- 本月总场次统计

### 3.4 数据持久化
- localStorage 存储 appointments、colors、recentTeammates、recentLoadouts

---

## 4. 技术实现细节

### 4.1 时间计算

```javascript
const START_HOUR = 12;   // 12:00
const END_HOUR = 25;     // 次日 01:00 (25:00)
const TOTAL_SLOTS = (END_HOUR - START_HOUR) * 2; // 26 slots (每30分钟一个)
const SLOT_HEIGHT = 80;  // 每个槽位高度 80px
```

### 4.2 CSS Grid 布局

```css
.calendar {
  display: grid;
  grid-template-columns: 42px repeat(7, 1fr);
}
```

第一列是时间标签，后7列是周一到周日。

### 4.3 色块定位

使用 `getBoundingClientRect()` 计算色块的绝对位置：

```javascript
const calRect = calendar.getBoundingClientRect();
const colRect = firstDayCol.getBoundingClientRect();
block.style.left = (colRect.left - calRect.left + 1) + 'px';
block.style.top = (startSlot * SLOT_HEIGHT + headerHeight) + 'px';
```

### 4.4 冲突检测

```javascript
function hasConflict(date, startTime, endTime, excludeId) {
  return appointments.some(a => {
    if (a.id === excludeId) return false;
    if (a.date !== date) return false;
    return !(endTime <= a.startTime || startTime >= a.endTime);
  });
}
```

### 4.5 热力图分级

```javascript
function getHeatmapClass(gamesCount) {
  if (gamesCount <= 0) return 'hm-0';
  if (gamesCount <= 2) return 'hm-1';
  if (gamesCount <= 4) return 'hm-2';
  // ... 最多 hm-8
}
```

---

## 5. 关键文件结构

```
d:\app\Vibe Coding\今天上工了吗\
├── index.html          # 主文件（约47KB，包含HTML+CSS+JS）
├── HANDOFF.md          # 本文档
```

所有代码集中在单个 `index.html` 文件中。

---

## 6. 关键代码片段

### 6.1 配色数组

```javascript
const PALETTE = [
  '#AABDCD', '#ADC9B9', '#C7BEB2', '#B2B2C6', '#C8B4B7'
];
```

### 6.2 热力图CSS

```css
.mc-day.hm-0 { background: #F1F4F7 !important; }
.mc-day.hm-1 { background: rgba(173, 201, 185, 0.15) !important; }
.mc-day.hm-2 { background: rgba(173, 201, 185, 0.3) !important; }
/* ... */
.mc-day.hm-7 { background: #ADC9B9 !important; }
.mc-day.hm-8 { background: #9EBBAB !important; }
```

### 6.3 时间选择下拉框

支持次日 00:00 和 01:00：

```javascript
const timeOptions = [];
for (let h = START_HOUR; h <= END_HOUR; h++) {
  const displayHour = h > 24 ? h - 24 : h;
  const label = h > 24 ? `次日${displayHour}` : `${displayHour}`;
  timeOptions.push({ value: `${String(h).padStart(2,'0')}:00`, label: `${label}:00` });
  timeOptions.push({ value: `${String(h).padStart(2,'0')}:30`, label: `${label}:30` });
}
```

---

## 7. 已解决的问题

| 问题 | 解决方案 |
|------|----------|
| 周日不显示 | 移除 min-width: 700px，使用 width: 100% |
| 删除按钮不响应 | 使用 data-action + 事件委托 |
| 删除时删掉两个预约 | 改用 findIndex + splice |
| 时间网格布局乱码 | 改用绝对定位 + getBoundingClientRect |
| 冲突预约点击无响应 | 禁止冲突提交，不再显示冲突色块 |
| 色块滚动超出标题 | 标题 z-index: 5，高于时间标签 z-index: 3 |

---

## 8. 当前状态

- ✅ 周视图日历完整显示
- ✅ 预约添加/编辑/删除功能正常
- ✅ 冲突检测阻止提交
- ✅ 统计热力图显示场次
- ✅ 移动端响应式布局
- ✅ YoKi配色方案应用
- ✅ 横线贯穿页面（每小时一条）
- ✅ 时间栏文字置顶显示
- ✅ 周末日期红色标记
- ✅ 空状态无图标

---

## 9. 如何测试

### 本地测试
```bash
cd "d:\app\Vibe Coding\今天上工了吗"
python -m http.server 8000 --bind 0.0.0.0
```

访问: http://localhost:8000

### 手机测试
确保手机和电脑同一WiFi，访问: http://192.168.0.2:8000

---

## 10. 后续可优化

- [ ] 添加导出/导入功能
- [ ] 添加周统计汇总
- [ ] 添加队友管理页面
- [ ] 支持深色模式
- [ ] 添加通知提醒功能

---

**文档生成时间**: 2026-06-26  
**版本**: v1.0