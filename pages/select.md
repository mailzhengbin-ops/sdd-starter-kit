# 选卡页面
## 学习
用户通过内容选择器（ContentSelector），勾选本次需要抽背的内容，支持选择整个卡组、子卡组或单张卡片。

@Layout(TwoColumn(6:5))
@Action(click(open(内容选择器)))

> 内容选择器基于ScrollArea/Collapsible/Checkbox/Sheet构建

### 我的卡组
### 错题本

## 卡组仓库

用户在此选择要抽背的卡组
@Component: Tabs

### 系统卡组

@Layout: Two-Column
@Interaction: 用户点击某一卡组后弹出dialog卡组详情页，用户确认后选择

### 用户卡组

# 卡组详情页
| 卡组信息 | 示例 |
|---|---|
| 卡组名称 | 刑法学 |
| 卡组封面 | 封面图 |
| 卡组简介 | 根据《刑法学》（马克思主义理论研究和建设工程重点教材）设计，适合2028年法律硕士研究生备考 |
| 卡片数 | 120 张 |
| 子卡组数 | 5 个 |
| 创建者 | 官方 |
