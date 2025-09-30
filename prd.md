Project: PetAdGen AI（MVP，视频优先，模板静态路由）
Spec Version: FE-Spec v1.0.1（与 PRD v1.0.1 对齐）
Tech Stack（前端）: Next.js App Router + TypeScript + Tailwind + shadcn/ui（仅作基础组件库）
语言: 站点对外 英文（EN-only）；本文档为中文说明。
不含: 视觉设计细节/样式稿/像素规范。

0. 总体原则

路由静态化：模板页使用 /studio/template/<slug>，每个模板 SSR 与独立 SEO。

视频优先：唯一主按钮 Generate Video；Pro=图+视频打包，Free=仅图。

最少输入：一个 Prompt（可空），场景 & 宠物类型都写在 Prompt。

关键帧与视频 统一 Aspect Ratio（默认 9:16）。

1. 路由与页面清单
/                          # Home
/studio                    # Studio（通用工作台）
/studio/template/<slug>    # Studio（预选模板，静态路由，SSR） — 6 个固定 slug
/result/[id]               # 结果页
/pricing                   # 价格
/auth                      # 登录/注册（可合并单页切换） 
/privacy                   # 隐私
/terms                     # 条款
/contact                   # 联系我们
/sitemap.xml               # 站点地图（包含 /studio/template/*）
/robots.txt


模板 slug（固定 6 个）：

smart-pet-devices

pet-packaged-goods

pet-food-serving

cat-litter

pet-beds-furniture

dog-leashes-collars

2. 目录建议（仅供参考）
src/
  app/
    layout.tsx
    page.tsx                         # Home
    studio/
      page.tsx                       # 通用工作台
      template/
        [slug]/
          page.tsx                   # 模板页（SSR 可选）
    result/[id]/page.tsx
    pricing/page.tsx
    auth/page.tsx
    privacy/page.tsx
    terms/page.tsx
    contact/page.tsx
  components/
    header.tsx
    footer.tsx
    upload-box.tsx                   # 上传组件（含3张参考图与文案）
    template-grid.tsx                # 模板网格
    aspect-ratio-selector.tsx        # 比例选择器（9:16 默认）
    prompt-input.tsx                 # 单行输入（结构化/自由均可）
    generate-button.tsx              # 生成按钮（禁用/加载态）
    progress-overlay.tsx             # 两段进度提示 Step 1/2, Step 2/2
    result-media.tsx                 # 结果展示（视频/图片）
    upgrade-card.tsx                 # Free 升级提示卡
    faq.tsx
    video-carousel.tsx               # 案例短视频轮播
    toast-provider.tsx
    analytics.tsx                    # 埋点封装
  lib/
    api.ts                           # fetch wrappers
    prompts.ts                       # Prompt 占位文案/示例
    template-meta.ts                 # slug->template 映射、默认 meta
    seo.ts                           # 统一 SEO helper
    validators.ts                    # 前端基本校验
    tracking.ts                      # 埋点事件常量
  types/
    index.ts                         # TypeScript 接口
  styles/
    globals.css

3. 全局约定

响应式断点：sm(≥640) / md(≥768) / lg(≥1024) / xl(≥1280)。

可访问性：所有表单元素需 label 或 aria-label；进度组件用 aria-live="polite"。

加载/骨架：页面首屏与主模块提供 Skeleton 占位；按钮加载态防二次点击。

错误提示：toast（shadcn/ui 的 <Toast/>），统一文案。

埋点：见 §9 事件表。

4. 页面规格
4.1 Home (/)

目标： 引导进入 /studio 或 /studio/template/<slug>，传达“宠物广告生成”。
模块结构：

Header（Logo、导航：Templates、Pricing、Sign in）

Hero（背景为高质量图片轮播）

H1: “Create Pet Product Ads with AI”

Sub: “Upload a product photo, generate a high-quality keyframe in ~10 seconds. Pro turns it into a 3–5s vertical clip.”

CTA: Start Generating → /studio

See It in Action（案例短视频轮播）

循环静音 <video>；每张卡片含 1 帧 Before/After 静帧

Templates 网格（6 张卡片）

卡片点击链接：/studio/template/<slug>（静态路由）

每卡显示模板名（含 Pet/Dog/Cat 语义）

Why/FAQ（纯文案与要点）

Footer（Privacy/Terms/Contact 链接）

SEO： 标题/描述，案例 VideoObject JSON-LD。

4.2 Studio 通用工作台 (/studio)

目标： “产品优先 → 选模板 → Aspect Ratio → Prompt（可空）→ 一键生成视频”。
布局（自上而下）：

上传产品图（必填） —— 组件：<UploadBox/>

约束：JPG/PNG，≤10MB，长边≥1200px（推荐≥2048）

仅 3 张参考图 + 文案提醒（EN）：

Good: 白底/无遮挡/居中/清晰

Bad: 复杂背景/遮挡

Bad: 低清/过曝/反光

文案例：“Best results: clean white background, no occlusion, centered product, sharp edges.”

模板选择（必选） —— 组件：<TemplateGrid/>

展示 6 卡；默认高亮“上次使用”或项目设定默认

视频比例（必选） —— 组件：<AspectRatioSelector/>

选项：9:16（默认） / 1:1 / 16:9

说明：Keyframe & Video use the same aspect ratio

Prompt（可选，单行） —— 组件：<PromptInput/>

占位示例（EN）：
scene=living room; light=soft; tone=warm; motion=push; seconds=3; pet=dog; breed=shiba

主按钮（唯一） —— 组件：<GenerateButton/>

文案：Generate Video

状态：禁用（未上传或未选模板）/ 加载态

点击后：

Pro：调用 POST /api/jobs（job_type=auto），随后弹出 <ProgressOverlay/>

Free：同上，但后端创建 image_job，完成后跳转 /result/[id]（顶部升级卡）

进度覆盖层 —— 组件：<ProgressOverlay/>

Step 1/2: “Designing the perfect scene…”（关键帧）

Step 2/2: “Bringing your product to life…”（视频）

细文：Keyframe ≈10s；Video may take longer

交互禁用逻辑：

上传图未完成 → 模板/比例/Prompt 可选，但按钮禁用

模板未选 → 按钮禁用

比例默认已选（9:16）→ 用户可改

4.3 Studio 模板页 (/studio/template/<slug>)

目标： 入页即预选模板（静态路由，利于 SEO）。
与 /studio 的差异：

顶部显示该模板 简介（英文 1–2 句）

<TemplateGrid/> 可仍显示全部模板，但当前模板卡高亮

SSR/独立 <title>/<meta>/canonical（见 lib/template-meta.ts）

4.4 Result (/result/[id])

目标： 展示结果，Pro 播放视频；Free 强引导升级生成视频。
结构：

Pro 用户

顶部：若视频仍在渲染，显示 <ProgressOverlay/> 的 Step 2/2

完成：组件 <ResultMedia/> 播放视频（静音循环），下方提供关键帧图片下载

Free 用户

顶部大卡 <UpgradeCard/>：

Title: “Turn this into a 3–5s motion poster”

Sub: “Premium motion with subtle camera move. Perfect for TikTok/Reels/Shorts.”

CTA: “Upgrade to Pro & Generate Video”

下方：关键帧图片 <ResultMedia/>（按所选比例）+ 下载

状态获取：

初次进入：调用 GET /api/jobs/{job_id}

轮询策略：2–3s/次，直到 VIDEO_DONE | IMAGE_DONE | FAILED

失败：toast + “Try again” 按钮（不强制实现重试逻辑，MVP 可回 /studio）

4.5 Pricing / Auth / Legal / Contact

Pricing：展示积分与套餐（可静态）

Auth：邮箱+密码 / Magic Link（前端表单与校验）

Privacy / Terms：静态文案页

Contact：表单（Name/Email/Message），提交后 toast；防垃圾

5. 组件接口（TypeScript 约定，示意）
// types/index.ts
export type TemplateSlug =
  | 'smart-pet-devices'
  | 'pet-packaged-goods'
  | 'pet-food-serving'
  | 'cat-litter'
  | 'pet-beds-furniture'
  | 'dog-leashes-collars';

export type AspectRatio = '9:16' | '1:1' | '16:9';

export interface CreateJobPayload {
  job_type: 'auto';                 // 后端据身份判断：Pro=video, Free=image
  template_id: string;              // slug -> id 映射
  product_image_url: string;
  aspect_ratio: AspectRatio;
  user_prompt_raw?: string | null;
}

export type JobStatus =
  | 'PENDING'
  | 'IMAGE_RENDERING'
  | 'IMAGE_DONE'
  | 'VIDEO_RENDERING'
  | 'VIDEO_DONE'
  | 'FAILED';

export interface JobResponse {
  status: JobStatus;
  image_url?: string | null;
  video_url?: string | null;
  aspect_ratio?: AspectRatio;
  error?: string | null;
  credits_charged?: number;
}


UploadBox

type UploadBoxProps = {
  onUploaded: (url: string) => void;
  accept?: string; // "image/png,image/jpeg"
  maxSizeMB?: number; // 10
  minLongEdge?: number; // 1200
};


TemplateGrid

type TemplateGridProps = {
  selected?: TemplateSlug | null;
  onSelect: (slug: TemplateSlug) => void;
  source?: 'direct' | 'template_page'; // 埋点
};


AspectRatioSelector

type AspectRatioSelectorProps = {
  value: AspectRatio;               // 默认 '9:16'
  onChange: (value: AspectRatio) => void;
  options?: AspectRatio[];          // 默认 ['9:16','1:1','16:9']
};


PromptInput

type PromptInputProps = {
  value?: string;
  onChange: (v: string) => void;
  placeholder?: string; // 提示包含 scene/motion/pet 示例
  maxLength?: number;   // 可设 300
};


GenerateButton

type GenerateButtonProps = {
  disabled: boolean;
  loading: boolean;
  onClick: () => void;
  isPro: boolean;                   // 决定副文案
};


ProgressOverlay

type ProgressOverlayProps = {
  step: 1 | 2;                      // 1=关键帧, 2=视频
  description: string;              // 动态文案
  subtext?: string;                 // "Keyframe ≈10s..."
  visible: boolean;
};


ResultMedia

type ResultMediaProps = {
  imageUrl?: string | null;
  videoUrl?: string | null;
  aspectRatio: AspectRatio;         // 用于容器占位与样式
  autoPlay?: boolean;               // 视频循环静音
};


UpgradeCard（Free）

type UpgradeCardProps = {
  onUpgrade: () => void;
};

6. 主要用户流与状态机（前端视角）
6.1 Studio 发起任务

前置条件：已上传 product_image_url + 已选模板 + 已选 aspect_ratio（默认 9:16）

onClick Generate → POST /api/jobs（Payload 见上）

成功：返回 job_id，显示 <ProgressOverlay step=1>

轮询：GET /api/jobs/{id}

IMAGE_DONE（Pro）→ step=2；（Free）→ 跳转 /result/[id]

VIDEO_DONE → 跳转 /result/[id]

FAILED → toast 错误

6.2 Result 轮询

初次进入调用 GET /api/jobs/{id}

若 VIDEO_RENDERING：显示 <ProgressOverlay step=2>

成功：渲染 <ResultMedia/>（视频或图片）

失败：toast + 回到 /studio

7. API 对接（前端调用约定）

创建任务 POST /api/jobs（JSON）

入参：CreateJobPayload

出参：{ job_id: string, status: 'PENDING' }

查询任务 GET /api/jobs/{job_id}

出参：JobResponse（含 status/image_url/video_url/aspect_ratio/error）

错误码：非 2xx 显示 toast：“Something went wrong. Please try again.”

8. SEO 与静态模板页

模板页（6 个）SSR 渲染 <title>/<meta> 与 canonical；纳入 sitemap.xml。

Home 案例视频加 VideoObject JSON-LD。

不生成 /studio?template=...；如存在历史链接，做 301 → /studio/template/<slug>。

9. 埋点（事件与字段）

hero_start_generating_click

template_card_click（path:/studio/template/<slug>）

studio_upload_image（size, longEdge, mime）

studio_template_select（template_id, source:direct|template_page）

studio_aspect_ratio_select（ratio:9:16|1:1|16:9）

studio_generate_click（is_pro, template_id, has_prompt, has_pet_key, aspect_ratio）

job_image_done（latency_ms）

job_video_done（latency_ms）

job_failed（stage:image|video, error_code）

result_upgrade_click（Free）

download_image|download_video

10. 校验与容错（前端）

上传：类型校验（jpeg/png），大小 ≤10MB，长边 < 1200 时警告继续；无图禁止提交。

模板/比例：未选模板或比例（初始化默认 9:16）→ 禁用按钮。

Prompt：长度上限 300 字符；不做复杂校验（服务端解析）。

网络：请求失败重试 1 次；仍失败 toast。

超时：轮询超过 N 次（例如 20）提示“taking longer than usual”，继续轮询或允许返回 Studio。

11. 无障碍与响应式

所有控件 label/aria-label；进度区 aria-live="polite"。

移动端：模块垂直栈；模板网格两列；比例选择器用 RadioGroup；Prompt 单行。

桌面端：两栏或单栏均可，由设计决定；本规范不约束样式。

12. 文案（英文，放占位）

Hero CTA: Start Generating

Upload helper: “Best results: clean white background, no occlusion, centered product, sharp edges.”

Progress:

Step 1/2: Designing the perfect scene…

Step 2/2: Bringing your product to life…

Subtext: Keyframe ≈10s in typical cases. Video may take longer.

Result Free Card:

Turn this into a 3–5s motion poster

Premium motion with subtle camera move. Perfect for TikTok/Reels/Shorts.

Upgrade to Pro & Generate Video

13. 交付验收（前端）

路由与模板静态页可访问，模板卡链接正确。

Studio：上传 → 选模板 → 选比例（默认 9:16）→ Prompt（可空）→ Generate Video（按钮状态正确）。

进度覆盖层两段文案展示正确；Free 跳 Result 有升级卡；Pro 视频可播放。

关键帧与视频输出比例一致（容器样式随比例变化）。

错误处理与埋点可用；SEO 基本元信息齐全。