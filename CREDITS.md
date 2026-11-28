# 素材来源与许可证

| 素材 | 作者 | 来源 | 许可证及署名 |
| --- | --- | --- | --- |
| 小熊角色、派对涂鸦和招式图标 | 拍拍熊项目 | `src/ui/art.tsx` 内的原创 SVG | 项目内素材，无外部署名要求 |
| 擂台、瞄准标记、攻击轨迹及基础拍手动效 | 拍拍熊项目 | `src/ui/Arena.tsx`、`src/ui/battle.css` 内的原创 SVG 和 CSS | 项目内素材，无外部署名要求 |
| 12 招演出、受击和清零效果 | 拍拍熊项目 | `src/ui/ArenaEffects.tsx`、`src/ui/effects.css` 内的原创 SVG 和 CSS | 项目内素材，无外部署名要求 |
| 对局音效、拍手回退音效 | 拍拍熊项目 | `src/play/audio.ts` 内的原创合成音色 | 项目内素材，无外部署名要求 |
| 拍手实录 `src/assets/audio/clap-1.wav` 和 `clap-2.wav` | MattRuthSound | [Two quick spaced claps close up, take 001](https://freesound.org/people/MattRuthSound/sounds/561563/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。剪为两声，调整响度与间隔。 |

在 `src/ui/assets.tsx` 的 `artwork` 中按角色序号与姿态或招式 ID 配置素材。静态图像可使用 PNG、SVG、WebP，也可通过 `sprite` 指定精灵图中的裁剪区域。缺失或加载失败时用内置图形。

在 `src/play/audio.ts` 的 `cueFiles` 中可按音效 ID 填入 Vite 导入的 WAV、OGG 或 MP3 URL。音频解锁后开始加载和解码，成功的文件会缓存，加载中或失败时使用合成音效。单回合最多播放三类招式音效，音频服务同时限制活跃音效数量。

引入外部素材时在此登记作者、原始来源链接、许可证及必要署名。

## 背景音乐

| 场景与本地文件 | 曲目和作者 | 试听与来源 | 许可证 |
| --- | --- | --- | --- |
| 首页 · `src/assets/audio/bgm-lobby.ogg` | 旅先の夜 · BGMer | [官方试听与下载](https://bgmer.net/music/345/) | [BGMer 使用条款](https://bgmer.net/terms/) |
| 游戏对局 · `src/assets/audio/bgm-battle.ogg` | 放課後の教室で · BGMer | [官方试听与下载](https://bgmer.net/music/041/) | [BGMer 使用条款](https://bgmer.net/terms/) |

BGMer 允许将曲目免费用于游戏和商用项目，允许剪辑，署名可选。曲目版权由 BGMer 保留，禁止冒充作者、未经许可将曲目作为音乐发行或销售，以及注册 Content ID。本项目使用两首曲目的短版，剪去首尾静音，对循环接缝做交叉淡化并转为 Ogg Vorbis。《旅先の夜》降低 3 dB，使其响度接近对局曲目。
