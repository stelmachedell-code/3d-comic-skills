# 单独指定的服装与定妆产品

**先识别群像卡。** 卡名标群像、多人共用一卡或指定并排时，按 [群像规范](group.md) 输出整组十七行，第 1、13、16、17 行仍逐字复制，第 15 行只取群像版。下文五行逐字、三幅与单人取景要求仅适用于单人卡。

普通人物、设计华服、改衣、改词、剧本资产和人物变体一律用 [标准十七行](prompt-fields.md)。默认只给中文，五行固定中自带英文的部分照录。“古装”“现代”“时尚”“棚拍”“真实材质”“双语”都不能单独触发更换画面。只有另点名的产品才走下面的分支。穿着效果始终采用 [共同 3D 漫剧画风](render.md) 与第 1、13、15、16、17 行原文。纯衣资产独立按下文执行。服装分册中的人台、姿态与原文不进入人物词。

## 同一款与多种交付

按 [本人特征与衣物重点](signature.md) 对照。纯衣只继承服装结构和固定件，人物在此基础上表现本人。不得把某件参考图里的面饰、义肢、手持物、局部小图或档案文字当成通用条件。

确认 [剧本时点](state.md) 与 [穿搭](wardrobe.md)，按 [目录](SKILL_GUIDE_3d_comic.md) 选款并结合 [配方](fashion-recipes.md) 定一套。图外记录集场、姓名、W 编号与状态后缀。内中外三层的穿脱关系、下装、鞋履、颜色、织物、装饰与脏破由一份中文定稿派生。连衣裙或缺层衣款依可见结构写，不能补出不存在的马甲。中英文均用穿着者本人左右，背面不能复制前扣。侧视只画朝向镜头一侧可见的痕迹，不把另一侧的徽饰或破口移过来。换装回查未消失的伤情，分清穿在外衣上的胸针与随身体走的腕伤。

- 只要服装就给纯衣。用户明确要服设双输出时，分开提供纯服三视图与穿着效果。双语表示一份设计的两种语言，默认配套按纯衣中文、纯衣英文、人物中文、人物英文的顺序。只要中文则只交中文。需要图片时每种资产默认选择一种语言出图一次。不要为两种语言生成两套造型。
- 人物正常只交标准板。若另行请求英文版本，十七个标题与固定五行按原文，只翻可变正文，语义含放松闭唇与无笑意。全文翻译稿必须由用户另行点明，单独交付，不覆盖标准稿。位置关系、色号、衣层与伤情一致。

### 仅限明确要求的无人纯衣

只有服装与实际装在衣物上的部件。用下列对应语言开头，接内领露边、中层开合、外层肩袖与腰节、裤裙及鞋，写清整套主辅色、材料明暗、工艺路径及下摆与鞋口关系。补侧面厚度、背缝与装饰收尾，再接末句。一个连续段落。凡是衣物自身的穿法，例如敞襟露出马甲、右袖上挽两折、拉链拉到领座，都直接写进纯衣词和人物词的【服化造】或【鞋子】对应行。人台只作隐形支撑，头颈、脸、手脚、发型、皮肤和人台本身均不入画。口袋、袖口、下摆的外撑和重力使空衣成立。冠饰、眼镜、贴身腕表与伤情只在人物词保留。衣物破损和污迹同步写入纯衣词与人物词的【服化造】或【鞋子】对应行。用户单要服饰附件时按点名范围。不要把角色板的骨相、风格原文、遮片或人物负向拼进来。

中文开头

> 单张 16:9 横向纯服装资产三视图，无边纯白底#FFFFFF，同一套穿戴从左至右严格正面、朝画面左的 90° 侧面、正背面。隐形支撑保持自然穿着体积，衣物开口内空透可见，不出现人物、人体部位、可见人台或支杆。三幅正交等尺度，肩线同高，鞋底对齐，最高衣缘至鞋底完整，轮廓之间留白。

中文末句

> UE5 级 3D 漫剧 PBR 服装建模，宽柔中性主光，接缝与叠层有真实厚度和短接触影。三幅同光同曝、全件清晰，画面无文字、水印、贴纸或额外视图。

英文开头

> One 16:9 landscape costume-only turnaround on a seamless pure white background (#FFFFFF). Show the same outfit in three orthographic views from left to right, straight front, exact 90-degree profile facing image left, and direct back. Invisible support preserves worn volume and leaves the garment openings hollow. No person, body parts, visible mannequin or support rig. Match scale and shoulder height, align soles and leave clear gaps around the complete silhouette from the highest garment edge to the soles.

英文末句

> UE5-quality 3D donghua costume with PBR materials. Broad neutral soft light reveals seam thickness and contact shadows between layers. Keep all three views sharp with matching illumination and exposure. No text, watermark, stickers or extra views.

### 双输出中的人物板

人物版沿用 [标准十七行](prompt-fields.md) 和完整第 15 行。无边纯白底 #FFFFFF，人物的局部特写、全身与遮片位置按原文执行。只要人物定妆、穿着照、换装前后或外文版，都不转为单幅、双视或无人正侧背。纯衣与人物分开成稿。

服装复用见 [同一礼裙](fashion-example.md)。平台技术分栏见 [交付验收](delivery.md)。
