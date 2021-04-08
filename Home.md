# 导入AssetBundle文件

## 什么是AssetBundle

捆绑Unity使用的资产(即资源)的文件。少女前线使用扩展名 \*.ab。

## 从设备导入到PC

它基于使用Android 4.4(KitKat)的NoxPlayer，因此根据您的环境可能有所不同。由于必须在PC上工作，因此建议尽可能使用Android仿真器。

1. 下载完Girls'Frontline的所有数据后，使用 `ES File Explorer` 转到下面的路径。
    - 中文服务器
        >(内部存储)/Android/data/com.sunborn.girlsfrontline.cn/files/Android/*.ab

    - 中国bilibili服务器
        >(内部存储)/Android/data/com.digitalsky.girlsfrontline.cn.bili/files/Android/*.ab

    - 韩国服务器
        >(内部存储)/Android/data/kr.twxy.and.snqx/files/Android/*.ab

    - 中国bilibili服务器
        >(内部存储)/Android/data/kr.twxy.and.snqx/files/Android/*.ab
2. 将文件粘贴到您的PC。对于NoxPlayer，将其粘贴到/mnt/shared/Other中，然后在PC的Nox_share文件夹中找到它。

## AssetBundle文件分类
- 注意
    * AssetBundle(*.ab)文件按资源类型分类。编写该文件在提取资源时很有用。它是按字母顺序写的。

    * 可能缺少文件或描述不正确的文件。始终欢迎您提供报告。

    * 在更新客户端版本 **2.012** 之后，与音频相关的现有AssetBundle消失了，并更改为 `.acb.bytes` 格式。

- `asset_textes.ab`
    - 包含游戏中几乎所有使用的文字。

- `charactor_(name).ab`
    - 有战术人型，铁血和军方，NPC以及SD图像和数据的插图。
    - 根据资源的类型，可以在名称后添加其他描述。自更新以来，spine2d数据和插图有时是分开的。

        附加说明 | 解释
        -------- | ----
        \_(数字) | 皮肤编号
        \_he | 审查的
        \_spine | spine2d(娃娃SD)数据
        ~~_jpvoice~~ | ~~日语音频数据~~

- `live2d_(name).ab`
    - 战术人型，战术童话和背景的Live2D数据被存储。
    - 假定除图像外的数据文件已加密。

- `resource_avgtexture(number).ab`
    - 包含主要用于游戏故事的CG/BG图像。

- `resource_cardavatar.ab`
    - 包含ID卡中使用的图标的图像。

- `resource_cardhomebg.ab`
    - 包含基本背景图像。

- `resource_fairy.ab`
    - 包含战术童话形象。 (普通/标清)

- `resource_icon_(name).ab`
    - 包含游戏中使用的图标。

        姓名 | 解释
        ----- | ----
        achievementicon | 成就图标
        emoji | 战术人型住宿SD泡泡
        enemy | (铁血，军方等)图标
        **equip** | **设备**
        furniture_(name) | 旅馆家具图标
        gift | 礼物(棒糖，蛋糕，皮等)
        item | 工具，资源，商店商品图标
        logo | 格里芬，Cheolblood，军方徽标
        medalflagbg | 装饰背景标志
        medalicon | 装饰图标
        mission | 全球总任务形象
        ops | 活动全球任务图片

- `resource_notebook.ab`
    - 包含用于咖啡馆记录簿的资源。

- `resource_title.ab`
    - 包含用于全局顶级标题的背景和文本图像。

- `resource_(name)_furniture.ab`
    - 包含家具资源。

- `sprites_(name).ab`
    - 包含用于少女前线的小精灵。

        姓名 | 解释
        --- | ---
        activemap | 通用全局资源(背景，子画面，按钮等)
        activityops |活动的全球资源(单一性，深入研究等)
        battlebackground.ab |战斗中的背景图片
        cardbg |身份证背景图片
        dorm | ~~??~~
        effect | ~~估计是枪口的火焰效果~~
        notebook | Cafe Recorder资源
        ui | UI资源(按钮，技能图标等)

- `(名称).acb.bytes`
    - 2.012更新后，已释放了bgm或日语音频AssetBundle中的原始文件。 * .acb.bytes文件还支持在提取器2.0及更高版本中对wav进行解密。