# 芝麻粒-F 主题仓库（七套兼容布局主题）

本仓库提供七套兼容布局主题包，以芝麻粒-F 3.10.0 正式版为适配目标，支持芝麻粒-F 的 **在线主题 / 主题订阅**。

## 订阅地址

在芝麻粒-F 中打开：**主题 → 在线主题 → 订阅 → 添加订阅**，填入：

```text
https://github.com/Axin-here/Sesame-F-Themes
```

软件会递归扫描仓库内所有 `.sftheme` 文件，本仓库主题位于 `themes/` 目录。

## 七套主题

| 主题 | 布局 | 主题包 |
| --- | --- | --- |
| 晶蓝轻透 | BLUE | [themes/sf43-blue.sftheme](themes/sf43-blue.sftheme) |
| 日光琥珀 | SUN | [themes/sf43-sun.sftheme](themes/sf43-sun.sftheme) |
| 雾紫行囊 | LILAC | [themes/sf43-lilac.sftheme](themes/sf43-lilac.sftheme) |
| 深海极光 | SEA | [themes/sf43-sea.sftheme](themes/sf43-sea.sftheme) |
| 薄荷年轮 | MINT | [themes/sf43-mint.sftheme](themes/sf43-mint.sftheme) |
| 朱砂月历 | DATE | [themes/sf43-date.sftheme](themes/sf43-date.sftheme) |
| 双览能量 | DUAL | [themes/sf44-dual.sftheme](themes/sf44-dual.sftheme) |

## 适配说明

- 双览能量版本为 `1.5`：保留 DUAL 布局与原壁纸，底栏选中项和未选中项在浅色、深色模式下均对齐晶蓝轻透配色；玻璃档位继续与其他主题一致。
- 已适配最新版四个主页面（首页、日志、配置、设置）、全部子菜单与独立页面、卡片/底栏/输入组件、Compose 弹窗和平台 AlertDialog。
- 主题背景新增形状：晶蓝=waves、日光=organic、雾紫=rings、深海=waves、薄荷=blocks、朱砂=organic。
- 樱花粉、芝麻树两套声明式样例不在本仓库发布范围内。
- 双览能量需要 [芝麻粒-F 3.10.0 正式版](https://github.com/Daqinshihuang/Sesame-F/releases/tag/v3.10.0) 或更新版本。3.10.0 包含 [DUAL 布局及底栏修复](https://github.com/Daqinshihuang/Sesame-F/pull/51)，不需要安装测试版。3.9.7 正式版请继续使用原六套布局。

## 直接导入

- 单个主题：下载 `themes/` 下任意 `.sftheme`，在 **主题 → 主题包 → 导入主题包** 选择导入。
- 六套主题合集：下载根目录 `Sesame-F-6-Themes.zip`；七套主题合集：下载根目录 `Sesame-F-7-Themes.zip`。解压合集后逐个导入 `.sftheme`；若当前版本的导入入口支持合集 ZIP，也可以直接选择 ZIP。

## 校验值


- `Sesame-F-6-Themes.zip` SHA-256：`BEB6B10A7220C8BD89C565E5F005ECCCED8A0640D0CFC6EF8C677AED1FE40380`
- `themes/sf44-dual.sftheme` v1.5 SHA-256：`76DDD487102946C3236D6600D96581927C1E95801449647AAA246C8781B43D4E`
- `Sesame-F-7-Themes.zip` SHA-256：`49B25102DB6B1D1213D2C4FB3694134B8340609EAC92F30A427E1D2DD4275403`

## 来源与授权

主题包源自 Sesame-F 项目的六套兼容布局主题，并完成全界面适配。项目整体沿用 GPL-3.0 授权，详见 [LICENSE](LICENSE)。
