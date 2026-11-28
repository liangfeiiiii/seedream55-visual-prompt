# 典型任务输出示范

以下 4 组范例展示中英文双语 Prompt 的组织方式、引用格式、文字引号规范与建议写法。

---

## 示范一：带文字排版的商业海报（文生图）

### 中文 Prompt
竖版新品咖啡商业海报，真实产品摄影结合干净的杂志排版。米白色微纹理纸质背景，画面中央摆放一包正面朝镜头的磨砂钴蓝色咖啡豆立袋包装，袋身印刷清晰：居中白色无衬线字“海风拼配”，下方小号字“中度烘焙 250g”。包装右侧配一小碟深色烘焙咖啡豆，柔和的晨光从左上方照入，在台面投下柔和自然阴影。海报顶部居中为深蓝色大写无衬线品牌标识“[品牌名]”，左下角为小号深蓝字促销信息“[新品价格]”，右下角为三行对齐的浅灰底冲煮参数卡片，文字清晰：“15g粉 / 225ml水”“水温 92℃”“萃取 2分10秒”。整体画面干净整齐，主次分明，无多余装饰文字。

### English Prompt
A vertical commercial poster for a new coffee release, combining realistic product photography with clean editorial typography. Set against a warm off-white subtly textured paper background, a matte cobalt-blue stand-up coffee bean pouch faces the camera in the center. Printed clearly on the pouch are centered white sans-serif text "海风拼配" and smaller text underneath reading "中度烘焙 250g". A small dish of dark roasted coffee beans sits to the right of the pouch. Soft morning sunlight enters from the upper left, casting gentle natural shadows across the surface. At the top center is a dark blue uppercase sans-serif brand wordmark "[品牌名]". In the bottom left is small dark blue promotional text "[新品价格]". In the bottom right is a neat light-gray card with three aligned lines of brewing parameters: "15g粉 / 225ml水", "水温 92℃", and "萃取 2分10秒". Clean layout with clear visual hierarchy and no extra stray text.

### 建议
1. 在即梦界面选择 `3:4` 竖版比例与 `2K` 或 `4K` 分辨率。
2. 生成前将 `[品牌名]` 和 `[新品价格]` 替换为你的实际信息；生成后重点逐字核对右下角数字与单位。

---

## 示范二：单图局部修图（增量修改 + 保留清单）

### 中文 Prompt
以 @图片1 为底图，仅修改画面中人物身上穿的黑色皮夹克，将其替换为浅卡其色灯芯绒外套，保留自然折痕与袖口厚度，衣领和拉链结构自然贴合身形。保持人物面部五官、发型、表情、站姿、手部动作、裤子、背景街景、原构图与光线方向完全不变，新外套的受光面与阴影和原图环境光自然融合。

### English Prompt
Using Image 1 as the base image, edit only the black leather jacket the person is wearing and replace it with a light khaki corduroy jacket, featuring natural fabric folds, realistic cuff thickness, and a collar and zipper that fit the body naturally. Keep the person's facial features, hairstyle, expression, posture, hands, pants, street background, original framing, and lighting direction completely unchanged. Match the new jacket's highlights and shadows seamlessly to the ambient light of Image 1.

### 建议
1. 在即梦输入框中上传原图并通过 `@` 关联为 `@图片1`。
2. 生成后重点检查领口、手腕与原图皮肤/背景交界处的边缘是否自然。

---

## 示范三：多图参考融合（明确角色分工）

### 中文 Prompt
以 @图片1 中的透明玻璃精华瓶作为产品主体，完整保留瓶身比例、滴管结构与瓶身原有标签文字；将产品放置在 @图片2 的浅米色洞石台面与水波光影环境中，仅借鉴 @图片2 的台面材质、温暖侧逆光与画面整体色调，不照搬 @图片2 中的任何其他物品或文字。产品居中偏下摆放，画面上方预留约三分之一干净留白用于后期加字，写实商业静物摄影风格，玻璃折射与台面投影真实自然。

### English Prompt
Use the clear glass serum bottle from Image 1 as the main product subject, preserving its exact bottle proportions, dropper structure, and original label text. Place the bottle into the light beige travertine stone surface and rippling water-light setting from Image 2, borrowing only the stone texture, warm side-backlighting, and overall color palette of Image 2 without copying any other objects or text from Image 2. Position the bottle slightly below center, leaving roughly the top third of the frame clean and open for later typography. Realistic commercial still-life photography with natural glass refraction and surface shadows.

### 建议
1. 按顺序上传产品原图（`@图片1`）和场景光影参考图（`@图片2`）。
2. 如需直接用于电商主图，界面可选择 `1:1` 或 `3:4` 比例；生成后核对瓶身原有标签文字是否保持清晰未变形。

---

## 示范四：原生 RGBA 透明底素材

### 中文 Prompt
原生 RGBA 透明背景，PNG 透明底独立素材，主体以外区域完全透明，无任何底色、无白色背景、无灰白棋盘格图案。画面中央为一只坐姿的毛绒小熊猫玩偶，3D 写实毛绒材质，棕红与奶油白毛色分明，表面绒毛纤维和耳朵边缘细毛清晰自然，黑色圆眼睛带柔和反光，正面微侧视角，柔和均匀棚拍漫射光，轮廓边缘干净无杂边。

### English Prompt
Native RGBA transparent background, isolated PNG asset with full alpha transparency outside the subject, no background color, no white backdrop, and no checkerboard pattern. Centered in the frame is a seated plush red panda toy rendered in realistic 3D plush material, with distinct reddish-brown and cream-white fur, crisp fine fuzz and soft stray fur fibers along the ears and silhouette, glossy dark round eyes with gentle catchlights, slight three-quarter front angle, soft even studio diffused lighting, and clean edges without color fringing.

### 建议
1. 生成并下载后，建议拖入设计软件或深色背景画布检查是否具备真实 Alpha 透明通道，确认边缘绒毛没有白边。
2. 如需做成一套多表情贴纸，可在下一轮基于本图要求“保持小熊猫造型与毛绒材质不变，改为举手挥舞动作”。
