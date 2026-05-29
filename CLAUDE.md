# PC 端无人厨房管理后台

## 项目概述

基于 React + Ant Design + Vite 的 PC 端无人厨房管理后台 Demo，重点在于界面展示和交互体验，所有数据使用 Mock 模拟。

## 技术栈

| 技术 | 用途 |
|------|------|
| React 18+ | 视图层 |
| React Router 6+ | 路由管理 |
| Ant Design 5+ | UI 组件库 |
| Vite | 构建工具 |
| dayjs | 日期处理 |

## 目录结构

```
pc/
├── src/
│   ├── main.jsx              # 入口文件
│   ├── App.jsx              # 根组件，包含所有路由配置
│   ├── router/
│   │   └── index.jsx        # 路由配置 + 菜单配置（menuItems）
│   ├── layouts/
│   │   └── MainLayout.jsx   # 主布局（固定高度 100vh）
│   ├── components/
│   │   ├── SideMenu/        # 左侧菜单组件
│   │   │   └── index.jsx    # 包含 findLabel 递归函数
│   │   └── TabNav/          # 顶部标签导航组件
│   │       └── index.jsx
│   ├── pages/
│   │   ├── Home/              # 首页
│   │   ├── Craft/             # 工艺管理
│   │   │   ├── Production/    #   生产工艺
│   │   │   ├── StirFryProgram/ #  炒菜机程序
│   │   │   ├── OvenProgram/   #   烤箱程序
│   │   │   └── PrepLib/       #   预处理库
│   │   ├── Dish/              # 餐品管理
│   │   │   ├── Library/       #   餐品库
│   │   │   ├── Ingredient/    #   原料库
│   │   │   ├── Cuisine/       #   餐品菜系
│   │   │   ├── Taste/         #   餐品口味
│   │   │   ├── Category1/     #   餐品一级分类
│   │   │   ├── Category2/     #   餐品二级分类
│   │   │   ├── Tag/           #   餐品标签
│   │   │   ├── PrepIngredient/ #  预处理后原料
│   │   │   └── CookedIngredient/ # 烹饪后原料
│   │   ├── Merchant/          # 商户管理
│   │   │   ├── Enterprise/    #   企业管理
│   │   │   ├── Canteen/       #   食堂管理
│   │   │   └── Account/       #   商户账号
│   │   ├── Device/            # 设备管理
│   │   │   ├── StirFryType/   #   炒菜机类型
│   │   │   ├── OvenType/      #   烤箱类型
│   │   │   ├── FryerType/     #   油炸炉类型
│   │   │   ├── CameraType/    #   摄像头类型
│   │   │   ├── List/          #   设备列表
│   │   │   ├── SeasoningType/ #   调料机类型
│   │   │   ├── RobotArmType/  #   机械臂类型
│   │   │   ├── Brand/         #   品牌管理
│   │   │   ├── ScreenVersion/ #   屏幕版本
│   │   │   ├── ScaleScreenType/ # 秤重屏类型
│   │   │   └── Container/     #   容器管理
│   │   └── System/            # 系统管理
│   │       ├── AppVersion/    #   APP版本
│   │       ├── OperationLog/  #   操作日志
│   │       ├── User/          #   用户管理
│   │       ├── Role/          #   角色管理
│   │       └── Menu/          #   菜单管理
│   ├── stores/
│   │   └── tabStore.jsx     # 标签页状态管理
│   ├── styles/
│   │   └── global.css       # 全局样式
│   └── mock/
│       └── data.js          # 各模块模拟数据
├── index.html
├── vite.config.js
└── package.json
```

## 启动命令

```bash
cd pc
npm install     # 首次运行或添加依赖后执行
npm run dev     # 启动开发服务器
```

## UI 风格

- **主题色**：橙色 #FF6B00
- **风格**：简约企业风，橙白主色调
- **按钮**：主操作按钮使用主题色背景（`ant-btn-primary`）
- **选中效果**：一二级菜单选中显示橙色

## 布局规范

- **整体**：固定高度 `height: 100vh; overflow: hidden`
- **菜单**：固定不滚动
- **导航栏**：固定不滚动
- **内容区**：flex 布局，内部滚动
- **分页**：固定在页面底部，不随列表滚动
- **列表 Table**：表头固定，内容区域滚动

## 菜单结构

```
├── 首页 (/home)
│
├── 工艺管理
│   ├── 生产工艺 (/craft/production)
│   ├── 炒菜机程序 (/craft/stir-fry-program)
│   ├── 烤箱程序 (/craft/oven-program)
│   └── 预处理库 (/craft/prep-lib)
│
├── 餐品管理
│   ├── 餐品库 (/dish/library)
│   ├── 原料库 (/dish/ingredient)
│   ├── 餐品菜系 (/dish/cuisine)
│   ├── 餐品口味 (/dish/taste)
│   ├── 餐品一级分类 (/dish/category-1)
│   ├── 餐品二级分类 (/dish/category-2)
│   ├── 餐品标签 (/dish/tag)
│   ├── 预处理后原料 (/dish/prep-ingredient)
│   └── 烹饪后原料 (/dish/cooked-ingredient)
│
├── 商户管理
│   ├── 企业管理 (/merchant/enterprise)
│   ├── 食堂管理 (/merchant/canteen)
│   └── 商户账号 (/merchant/account)
│
├── 设备管理
│   ├── 炒菜机类型 (/device/stir-fry-type)
│   ├── 烤箱类型 (/device/oven-type)
│   ├── 油炸炉类型 (/device/fryer-type)
│   ├── 摄像头类型 (/device/camera-type)
│   ├── 设备列表 (/device/list)
│   ├── 调料机类型 (/device/seasoning-type)
│   ├── 机械臂类型 (/device/robot-arm-type)
│   ├── 品牌管理 (/device/brand)
│   ├── 屏幕版本 (/device/screen-version)
│   ├── 秤重屏类型 (/device/scale-screen-type)
│   └── 容器管理 (/device/container)
│
└── 系统管理
    ├── APP版本 (/system/app-version)
    ├── 操作日志 (/system/operation-log)
    ├── 用户管理 (/system/user)
    ├── 角色管理 (/system/role)
    └── 菜单管理 (/system/menu)
```

## 开发规范

### 新增页面

1. 在 `pages/` 下创建模块目录和页面文件
2. 在 `App.jsx` 添加 Route，**path 必须与菜单 key 一致（带前导斜杠）**
3. 在 `router/index.jsx` 的 `menuItems` 添加菜单项
4. 在 `mock/` 下创建模拟数据文件（列表页需要）

### 菜单与标签联动

- 点击菜单时调用 `addTab({ key, label })` 添加标签
- `findLabel` 函数递归查找菜单 label，找不到返回 `null`
- 标签名、菜单名、页面标题三者必须一致

### 分页规范

- 默认每页 20 条
- 可选 10/20/50 条
- 模拟数据 100 条

## Mock 数据规范

- 使用工厂函数生成 100 条数据
- 字段贴合业务实际
- 导出列表数据和详情查询函数

## 注意事项

- Demo 项目，不需要真实后端接口
- 不需要登录认证、权限控制
- 保持代码简洁，避免过度工程化
