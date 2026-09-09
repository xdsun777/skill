# 图片属性选项库（问答时逐项列出，禁止漏项或自创选项）

> 用法：提问每一题时，把该维度下方的全部选项连同编号列给用户；选项后的括号内为可用于提示词的精确措辞（中文平台用中文词，MJ/SD 用英文关键词）。

---

## 1. 目标平台（决定提示词语言与格式）

| 编号 | 选项 | 说明 |
|---|---|---|
| A | 通用/即梦·豆包 | 输出中文提示词，逗号分隔，比例用文字注明 |
| B | Midjourney | 输出英文提示词 + `--ar x:y` 参数 |
| C | Stable Diffusion | 输出英文提示词 + 负面提示词 |
| D | DALL·E / GPT 生图 | 输出英文自然语言描述 |

---

## 2. 主题主体（Subject）

| 编号 | 选项 | 提示词措辞示例 |
|---|---|---|
| A | 人物 | portrait of a young woman / full-body shot of a man |
| B | 动物 | a white cat / a golden retriever |
| C | 植物/花卉 | cherry blossoms / a bonsai tree |
| D | 建筑/城市 | a traditional Chinese courtyard / futuristic skyscrapers |
| E | 食物/饮品 | a bowl of ramen / a cup of latte |
| F | 产品/商品 | a minimalist smartwatch / a leather handbag |
| G | 自然风景 | snow-capped mountains / tropical beach |
| H | 交通工具 | a vintage motorcycle / a red sports car |
| I | 奇幻生物/角色 | a dragon / an elf warrior |
| J | 抽象概念/图形 | flowing liquid metal / geometric shapes |
| K | 其他（自定） | 用户自己描述 |

**主体描述必须具体化**（本维度单独追问一次）：数量、种类/年龄性别、动作、服饰、表情、关键特征、道具。示例：
- 差："一只猫" → 好："一只橘白相间的猫，侧卧在木质窗台上，闭眼打盹，阳光照在毛上"
- 差："一个人" → 好："一位 30 岁亚洲女性，穿红色风衣，站在雨中，回头微笑"

---

## 3. 风格（Style）

| 编号 | 选项 | 英文关键词（MJ/SD 用） |
|---|---|---|
| A | 写实摄影 | photorealistic, 35mm photography |
| B | 电影感 | cinematic, film still |
| C | 3D 渲染 | 3D render, octane render, pixar style |
| D | 扁平插画 | flat illustration, vector art |
| E | 水彩 | watercolor painting |
| F | 油画 | oil painting, impasto |
| G | 水墨画 | ink wash painting, chinese ink |
| H | 日系动漫 | anime style, studio ghibli |
| I | 赛博朋克 | cyberpunk, neon dystopia |
| J | 像素风 | pixel art, 8-bit |
| K | 极简主义 | minimalist, clean composition |
| L | 超现实主义 | surrealism, dreamlike |
| M | 低多边形 | low poly, geometric |
| N | 手绘涂鸦 | hand-drawn sketch, doodle |
| O | 复古海报 | retro poster, vintage print |
| P | 国潮 | chinese trend, traditional elements, modern bold colors |

---

## 4. 构图与视角（Composition）

| 编号 | 选项 | 英文关键词 |
|---|---|---|
| A | 居中构图 | centered composition |
| B | 三分法构图 | rule of thirds |
| C | 对称构图 | symmetrical composition |
| D | 对角线构图 | diagonal composition |
| E | 特写 | close-up shot |
| F | 中景 | medium shot |
| G | 全身/远景 | full-body shot / wide shot |
| H | 大远景 | extreme wide shot |
| I | 俯视 | top-down view / bird's-eye view |
| J | 仰视 | low-angle view |
| K | 平视 | eye-level view |
| L | 45° 斜视角 | 45-degree angle / isometric view |
| M | 大量留白 | negative space, minimalist layout |

---

## 5. 光线（Lighting）

| 编号 | 选项 | 英文关键词 |
|---|---|---|
| A | 自然光 | natural light |
| B | 黄金时刻（日落前） | golden hour |
| C | 蓝色时刻（日出前/日落后） | blue hour |
| D | 逆光 | backlight, silhouette |
| E | 侧光 | side lighting |
| F | 顶光 | top lighting |
| G | 柔光 | soft light, diffused light |
| H | 硬光（强对比） | hard light, dramatic shadows |
| I | 霓虹光 | neon lighting |
| J | 烛光 | candlelight |
| K | 月光 | moonlight |
| L | 窗口光 | window light |
| M | 体积光（丁达尔） | volumetric light, god rays |
| N | 无特别要求 | 默认自然光，不写入提示词 |

---

## 6. 色彩（Color）

| 编号 | 选项 | 英文关键词 |
|---|---|---|
| A | 暖色调 | warm tones, amber |
| B | 冷色调 | cool tones, blue |
| C | 高饱和 | vibrant colors, high saturation |
| D | 低饱和/莫兰迪 | muted colors, morandi palette |
| E | 单色（同色系） | monochromatic |
| F | 黑白 | black and white |
| G | 撞色/互补色 | complementary colors, duotone |
| H | 渐变 | gradient colors |
| I | 粉彩 | pastel colors |
| J | 大地色 | earth tones |
| K | 随机/默认 | 不写入提示词 |

---

## 7. 画幅比例（Aspect Ratio）

| 编号 | 选项 | 用途 | MJ 参数 | 中文平台写法 |
|---|---|---|---|---|
| A | 1:1 | 头像/方图帖子 | --ar 1:1 | 正方形构图 |
| B | 4:5 | 小红书/INS 竖图 | --ar 4:5 | 4比5竖图 |
| C | 3:4 | 竖版海报 | --ar 3:4 | 3比4竖图 |
| D | 16:9 | 横屏/PPT/视频封面 | --ar 16:9 | 16比9横图 |
| E | 9:16 | 手机壁纸/短视频 | --ar 9:16 | 9比16竖屏 |
| F | 3:2 | 相机照片 | --ar 3:2 | 3比2横图 |
| G | 2:3 | 写真/竖版封面 | --ar 2:3 | 2比3竖图 |
| H | 1:2 | 电商长图 | --ar 1:2 | 1比2长图 |
| I | 21:9 | 影院横幅 | --ar 21:9 | 21比9超宽屏 |

---

## 8. 氛围情绪（Mood）

| 编号 | 选项 | 英文关键词 |
|---|---|---|
| A | 宁静 | peaceful, serene |
| B | 温馨 | cozy, warm |
| C | 欢快 | joyful, cheerful |
| D | 神秘 | mysterious, enigmatic |
| E | 梦幻 | dreamy, ethereal |
| F | 宏大史诗 | epic, majestic |
| G | 压抑 | gloomy, melancholic |
| H | 科技未来感 | futuristic, high-tech |
| I | 复古怀旧 | vintage, nostalgic |
| J | 惊悚 | eerie, horror |
| K | 治愈 | healing, soothing |
| L | 高级感 | premium, luxury, elegant |

---

## 9. 附加细节（可选项，开放式）

用于补足画面，用户可不答或选"无"。常见补充维度：
- **前景/背景**：如"前景有虚化绿植""背景是模糊的城市夜景"
- **天气**：晴/雨/雪/雾/多云/暴风雨
- **道具**：具体物品名称
- **文字**：需要文字时用引号标注（如 招牌写着"COFFEE"）
- **画质词**：超高清 8K（8k, ultra detailed）、细节丰富（highly detailed）、浅景深虚化（shallow depth of field, bokeh）、胶片颗粒（film grain）、锐利对焦（sharp focus）、电影调色（cinematic color grading）

---

## 完整提示词示例

### 示例一：中文通用（即梦/豆包）
一只橘白相间的猫侧卧在木质窗台上闭眼打盹，窗外是朦胧的雨天街道，写实摄影，居中构图，侧光，暖色调，胶片颗粒质感，氛围宁静，4比5竖图

### 示例二：Midjourney
an orange and white cat sleeping on a wooden windowsill, rainy street outside the window, photorealistic, centered composition, side lighting, warm tones, film grain, serene mood --ar 4:5 --v 6

### 示例三：Stable Diffusion
prompt: an orange and white cat sleeping on a wooden windowsill, rainy street outside, photorealistic, centered composition, side lighting, warm tones, film grain, highly detailed, 8k
negative prompt: blurry, low quality, deformed, extra limbs, bad anatomy, oversaturated
