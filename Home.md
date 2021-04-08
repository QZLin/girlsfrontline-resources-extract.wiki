# 导入AssetBundle文件
## 什么是AssetBundle
捆绑Unity使用的资产（即资源）的文件。少女前线使用*.ab扩展名。

## 从设备导入到PC
它基于使用Android 4.4（KitKat）的NoxPlayer，因此根据您的环境可能有所不同。由于必须在PC上工作，因此建议尽可能使用Android仿真器。

下载了Girls'Frontline的所有数据后，请转到下面ES 파일 탐색기的路径。
中文操作员服务器

（内部存储）/Android/data/com.digitalsky.girlsfrontline.cn/files/Android / *。ab

## 中文bilibili服务器

（内部存储）/Android/data/com.digitalsky.girlsfrontline.cn.bili/files/Android / *。ab

## 韩国服务器

（内部存储）/Android/data/kr.twxy.and.snqx/files/Android / *。ab

## 中文bilibili服务器

（内部存储）/Android/data/kr.twxy.and.snqx/files/Android / *。ab

将该文件粘贴到您的PC。如果/mnt/shared/Other是NoxPlayer Nox_share，则将其粘贴并在PC上的文件夹中找到它。
分类AssetBundle文件
注意

AssetBundle（* .ab）文件按资源类型分类。编写该文件在提取资源时很有用。它是按字母顺序写的。

可能有些文件丢失或描述不正确。始终欢迎您提供报告。

自客户端版本2.012更新以来，现有音频相关的AssetBundle已被删除.acb.bytes，并被一种格式替换。

asset_textes.ab

包含游戏中几乎所有使用的文本。
charactor_(이름).ab

其中有战术玩偶，铁血和常规士兵，NPC以及SD图像和数据的插图。

根据资源的类型，可以在名称后添加其他描述。自更新以来，spine2d数据和插图有时是分开的。

补充说明	解释
_（数字）	皮肤编号
_he	审查
_脊柱	spine2d（娃娃SD）数据
_jpvoice	日语语音数据
live2d_(이름).ab

存储战术玩偶，战术童话和背景的Live2D数据。
假定除图像以外的数据文件被加密。
resource_avgtexture(숫자).ab

包含主要用于游戏故事中的CG / BG图像。
resource_cardavatar.ab

包含ID卡中使用的图标的图像。
resource_cardhomebg.ab

包含基本背景图像。
resource_fairy.ab

包含战术童话的图像。（普通/标清）
resource_icon_(이름).ab

包含游戏中使用的图标。

姓名	解释
成就图标	成就图标
emoji	战术玩偶住宿SD泡泡
敌人	红色（铁血，正规军等）图标
设备	设备
家具_（名称）	旅馆家具图标
礼物	礼物（棒糖，蛋糕，皮等）
物品	工具，资源，商店商品图标
标识	格里芬，Cheolblood，正规军徽标
奖牌	装饰背景标志
勋章	装饰图标
使命	全球总任务形象
行动	活动全球任务图片
resource_notebook.ab

包含用于咖啡馆记录簿的资源。
resource_title.ab

包含用于全局顶部标题的背景和文本图像。
resource_(이름)_furniture.ab

包含家具资源。
sprites_(이름).ab

包含在“少女前线”中使用的精灵。

姓名	解释
活动地图	通用全局资源（背景，子画面，按钮等）
活动	活动的全球资源（单一性，深入研究等）
Battlebackground.ab	战斗中的背景图片
卡德	身份证背景图片
宿舍	??
影响	估计带有枪口火焰效果
笔记本	Cafe Recorder资源
洋葱	UI资源（按钮，技能图标等）
(이름).acb.bytes

在2.012更新之后，释放了原始bgm或日语音频AssetBundle中的文件。*.acb.bytes文件提取器2.0及更高版本还支持解密为wav。