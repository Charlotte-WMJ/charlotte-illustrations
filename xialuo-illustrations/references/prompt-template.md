# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Rounded and simple hand-drawn props. Use thin tablet-ink strokes on Xia Luo, props and arrows: visible pressure variation, tapered starts and ends, lightly uneven turns and subtle dry-nib edges. Preserve lots of white space. All visible text must be naturally handwritten Chinese, with slight baseline and spacing variations. Use sparse red/orange/blue annotations. No gradients, shadows, paper texture, heavy uniform vector strokes or PPT look.

Recurring IP character required:
Xia Luo (夏洛) is one soft, slightly flattened five-point star. Flat body #FFF0A8, outline and face #171717, a single charcoal #353535 oval interpreter earpiece on the character’s own RIGHT (viewer LEFT in front view). Short support and a thin mic boom reaching beside the mouth. Keep two short vertical dot eyes and a dash mouth in the lower middle by default. The top point is the head, side points are hands, and bottom points are feet. Use only the existing five rounded points to act. One point can curl or reach, the body can lean, and the object visibly responds to touch or force. Keep the star silhouette and headset readable, with no extra limbs, fingers, fixed creases or second ear cup.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：夏洛在哪里、哪个星角与什么道具接触、重心和动作方向如何、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Use near-black for the linework. Keep Xia Luo’s three specified colors fixed. Orange for main flow/path/arrows. Red only for key warnings/problems/results. Blue only for secondary notes or feedback/system state.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. It should be clear but not instructional, interesting but not childish, strange but clean.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强怪诞感：

```text
Regenerate with the same core meaning and simple layout. Make Xia Luo drive the action through visible leaning, movement of an existing star point, and a clear contact point or response in the props. Preserve the five-point shape, the right-side single headset and all three character colors. Keep the fine pen strokes and naturally handwritten labels.
```
