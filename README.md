# today-design-taste-frontend

```yaml
skill: design-taste-frontend
repo: https://github.com/AlibabaDamo888/today-design-taste-frontend
for: Today (todayai.cn) local skill
category: design
what: "做或评有辨识度的网站/落地页/产品页/仪表盘：按 brief 定艺术方向，配合普通语言文案与本地响应式浏览器检查；附 subskills、library、tools 脚本。"
use_when:
  - "做落地页、产品页、作品集"
  - "嫌页面一股 AI 味想重做"
  - "要对一个页面给设计批评"
not_for:
  - "只写文案（用 taste-copywriting）"
  - "后端 API 设计"
triggers:
  - "帮我做个落地页"
  - "这设计太 AI 了"
  - "这个页面好不好看"
  - "重做下首页设计"
skill_path: ~/.today/skills/user/design-taste-frontend/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-design-taste-frontend.git ~/.today/skills/user/design-taste-frontend
commands:
  - "node scripts/... 看脚本说明"
  - "读 subskills/ 与 references/"
input: "brief、页面或现有站点"
output: "成品页面 + 设计方向说明"
runtime: "提示词 + Node.js（可选跑检查脚本）；subskills/references 随包"
upstream: https://github.com/Leonxlnx/taste-skill
upstream_stars: "134464"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)（2026-12-28：134464 ★ · MIT · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-design-taste-frontend.git ~/.today/skills/user/design-taste-frontend
```

「说清楚你要做什么网站，我先定方向再动手」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
library/blocks.json
library/directions.json
library/generic.json
library/ideas.json
library/moves.json
library/norms.json
library/palettes.json
library/patterns.json
library/sites.json
library/stories.json
library/studied-moves.json
library/styles.json
library/type.json
references/architecture.md
references/backgrounds.md
references/cards.md
references/compose.md
references/copy-moves.md
references/copy-registers.md
references/copy-tells.md
references/copy-voice.md
references/copy.md
references/craft-checklist.json
references/craft.md
references/diagrams.md
references/drawing.md
references/effects-creative.md
references/effects-objects.md
references/effects-usage.md
references/expressive.md
references/frameworks.md
references/gate.md
references/grounds.md
references/icons.md
references/interactions.md
references/kit.md
references/layout-v4.md
references/layouts.md
references/library.md
references/mockups.md
references/moments.md
references/motion.md
references/perf.md
references/photos.md
references/picture-idea.md
references/scene.md
references/scenes.md
references/sections-library.md
references/sections.md
references/story.md
references/studio.md
references/system.md
references/three.md
references/tools.md
references/type-elements.md
references/upstream-skill.md
references/writing.md
scripts/aperture.mjs
scripts/architecture.mjs
scripts/ask-outcome.mjs
scripts/blocks-index.mjs
scripts/button.mjs
scripts/cast.mjs
scripts/choice-check.mjs
scripts/consistency.mjs
scripts/content-deal.mjs
scripts/copy-lint.mjs
scripts/craft-checks.mjs
scripts/direct.mjs
scripts/effects.mjs
scripts/finish-checks.mjs
scripts/fx-gallery.template.html
scripts/fx-lab.template.html
scripts/gate.mjs
scripts/gradient.mjs
scripts/ground.mjs
scripts/heading-copy.mjs
scripts/icons.mjs
scripts/idea-check.mjs
scripts/image-size.mjs
scripts/ink.mjs
scripts/inspect.mjs
scripts/layout.mjs
scripts/library.mjs
scripts/look.mjs
scripts/mascot.mjs
scripts/moments.mjs
scripts/motion-lint.mjs
scripts/move-deal.mjs
scripts/openings.mjs
scripts/page-rhythm.mjs
scripts/paint.mjs
scripts/part-fixtures.mjs
scripts/perf.mjs
scripts/photos.mjs
scripts/picture-idea.mjs
scripts/picture-phone-checks.mjs
scripts/place-address.mjs
scripts/poster.mjs
scripts/rates.mjs
scripts/rule-checks.mjs
scripts/scene-deal.mjs
scripts/scenes-index.mjs
scripts/screen-checks.mjs
scripts/section-index.mjs
scripts/shoot.mjs
scripts/sign.mjs
scripts/slip-checks.mjs
scripts/start.mjs
scripts/still-finish.mjs
scripts/story-check.mjs
scripts/story-motion.mjs
scripts/story.mjs
scripts/studied-import.mjs
scripts/study-checks.mjs
scripts/style.mjs
scripts/svg-quality.mjs
scripts/three-poster.mjs
scripts/type.mjs
scripts/lib/aperture-mask.mjs
scripts/lib/aperture-plate.mjs
scripts/lib/aperture-studio.mjs
scripts/lib/browser.mjs
scripts/lib/button-actions.mjs
scripts/lib/button-board.mjs
scripts/lib/button-fit.mjs
scripts/lib/button-ink.mjs
scripts/lib/button-layout.mjs
scripts/lib/button-shapes.mjs
scripts/lib/button-source.mjs
scripts/lib/calm-colour.mjs
scripts/lib/carry-route.mjs
scripts/lib/carry-sample.mjs
scripts/lib/carry.mjs
scripts/lib/cast-board.mjs
scripts/lib/cast-light.mjs
scripts/lib/cast-motion.mjs
scripts/lib/cast-shape.mjs
scripts/lib/cast-source.mjs
scripts/lib/close-callback.mjs
scripts/lib/composed.mjs
scripts/lib/deadline.mjs
scripts/lib/display-name.mjs
scripts/lib/files.mjs
scripts/lib/font.mjs
scripts/lib/frame-desk.mjs
scripts/lib/frame-engine.mjs
scripts/lib/frame-sites.mjs
scripts/lib/gradient-board.mjs
scripts/lib/gradient-engine.mjs
scripts/lib/headline-list.mjs
scripts/lib/help.mjs
scripts/lib/hero-carry.mjs
scripts/lib/hero-sig.mjs
scripts/lib/idea.mjs
scripts/lib/ink-board.mjs
scripts/lib/ink-screen.mjs
scripts/lib/ink-source.mjs
scripts/lib/kit-manifest.mjs
scripts/lib/layout-board.mjs
scripts/lib/layout-engine.mjs
scripts/lib/lettering-files.mjs
scripts/lib/lettering-ink.mjs
scripts/lib/lettering-lines.mjs
scripts/lib/lettering-stack.mjs
scripts/lib/lettering.mjs
scripts/lib/light-arrival.mjs
scripts/lib/light-css.mjs
scripts/lib/light-layout.mjs
scripts/lib/light-motion.mjs
scripts/lib/light-optics.mjs
scripts/lib/light-source.mjs
scripts/lib/look-assets.mjs
scripts/lib/look-motion.mjs
scripts/lib/look-page.mjs
scripts/lib/look-reflow.mjs
scripts/lib/look-report.mjs
scripts/lib/look-task.mjs
scripts/lib/mascot-flight.mjs
scripts/lib/mascot-fold.mjs
scripts/lib/mascot-forest.mjs
scripts/lib/mascot-marks.mjs
scripts/lib/mascot-metal.mjs
scripts/lib/mascot-player.mjs
scripts/lib/mascot-rig.mjs
scripts/lib/mascot-rive.mjs
scripts/lib/mascot-routes.mjs
scripts/lib/mascot-source.mjs
scripts/lib/mascot-stage.mjs
scripts/lib/mascot-studio.mjs
scripts/lib/mascot-svg.mjs
scripts/lib/mascot-swim.mjs
scripts/lib/motion-deal.mjs
scripts/lib/motion-stage.mjs
scripts/lib/named-items.mjs
scripts/lib/navigation.mjs
scripts/lib/net.mjs
scripts/lib/opening-drift.mjs
scripts/lib/paint-board.mjs
scripts/lib/paint-contrast.mjs
scripts/lib/paint-css.mjs
scripts/lib/paint-engine.mjs
scripts/lib/paint-roles.mjs
scripts/lib/paint-source.mjs
scripts/lib/parts.mjs
scripts/lib/pattern-check.mjs
scripts/lib/perf-big.mjs
scripts/lib/photo-band.mjs
scripts/lib/photo-grade.mjs
scripts/lib/photo-pair.mjs
scripts/lib/photo-subject.mjs
scripts/lib/poster-engine.mjs
scripts/lib/poster-fit.mjs
scripts/lib/poster-page.mjs
scripts/lib/poster-source.mjs
scripts/lib/poster-studio.mjs
scripts/lib/poster-words.mjs
scripts/lib/proc.mjs
scripts/lib/rates-css.mjs
scripts/lib/rates-model.mjs
scripts/lib/rates-view.mjs
scripts/lib/scene-checks.mjs
scripts/lib/scene-stage.mjs
scripts/lib/script-tags.mjs
scripts/lib/serve.mjs
scripts/lib/shader-templates.mjs
scripts/lib/sheet-board.mjs
scripts/lib/sheet-source.mjs
scripts/lib/sign-board.mjs
scripts/lib/sign-draw.mjs
scripts/lib/sign-glyphs.mjs
scripts/lib/sign-motion.mjs
scripts/lib/sign-profile.mjs
scripts/lib/sign-ruler.mjs
scripts/lib/sign-source.mjs
scripts/lib/sign-stamp.mjs
scripts/lib/story-art.mjs
scripts/lib/story-board.mjs
scripts/lib/story-motion.mjs
scripts/lib/story-routes.mjs
scripts/lib/story-sequence.mjs
scripts/lib/story-shift.mjs
scripts/lib/study-measure.mjs
scripts/lib/style-catalogue.mjs
scripts/lib/style-export.mjs
scripts/lib/style-folders.mjs
scripts/lib/style-history.mjs
scripts/lib/style-picture.mjs
scripts/lib/style-random.mjs
scripts/lib/style-type.mjs
scripts/lib/watchdog.mjs
scripts/lib/words-board.mjs
scripts/lib/words-fit.mjs
scripts/lib/words-source.mjs
subskills/brand-mark/SKILL.md
subskills/brand-mark/check.mjs
subskills/brand-mark/example/favicon.svg
subskills/brand-mark/example/index.html
subskills/brand-mark/example/mark.svg
subskills/brand-mark/example/style.css
subskills/character/SKILL.md
subskills/character/drawing.md
subskills/data-picture/SKILL.md
subskills/data-picture/check.mjs
subskills/data-picture/example/fixture.mjs
subskills/data-picture/example/index.html
subskills/data-picture/example/style.css
subskills/illustrate/SKILL.md
subskills/illustrate/check.mjs
subskills/illustrate/example/index.html
subskills/illustrate/example/share.svg
subskills/illustrate/example/style.css
subskills/image-direction/SKILL.md
subskills/image-direction/check.mjs
subskills/image-direction/example/index.html
subskills/image-direction/example/style.css
subskills/index/SKILL.md
subskills/mascot/SKILL.md
subskills/mascot/check.mjs
subskills/mascot/example/favicon.svg
subskills/mascot/example/index.html
subskills/mascot/example/poses.svg
subskills/mascot/example/style.css
subskills/objects/SKILL.md
subskills/operations/SKILL.md
subskills/photographic/SKILL.md
subskills/print/SKILL.md
subskills/signal/SKILL.md
subskills/space/SKILL.md
subskills/type/SKILL.md
subskills/workspace/SKILL.md
tools/build-lab.mjs
tools/chart.mjs
tools/cli.mjs
tools/demo-materials.css
tools/demo-palette.css
tools/demo.html
tools/device.mjs
tools/divider.mjs
tools/draw.mjs
tools/edition-icon.svg
tools/edition-orbit.svg
tools/edition-share.png
tools/edition-share.svg
tools/edition-type.css
tools/edition.html
tools/frame.mjs
tools/grade.mjs
tools/gradient.mjs
tools/grain.mjs
tools/lab-bundle.js
tools/lab.html
tools/lab.js
tools/object.mjs
tools/organza.png
tools/package.json
tools/palette.mjs
tools/pattern.mjs
tools/png.mjs
tools/route-device.css
tools/route-distance.svg
tools/route-frame.css
tools/route-grade.css
tools/route-mark.css
tools/route.html
tools/scribble.mjs
tools/shadow.mjs
tools/shape.mjs
tools/share.mjs
tools/surface.mjs
tools/typescale.mjs
tools/lib/chart.js
tools/lib/colour.js
tools/lib/common.js
tools/lib/contours.js
tools/lib/device.js
tools/lib/divider.js
tools/lib/frame.js
tools/lib/grade.js
tools/lib/gradient.js
tools/lib/grain.js
tools/lib/object.js
tools/lib/palette.js
tools/lib/pattern.js
tools/lib/scribble.js
tools/lib/shadow.js
tools/lib/shape.js
tools/lib/share-marks.js
tools/lib/share.js
tools/lib/show-svg.js
tools/lib/show.js
tools/lib/surface.js
tools/lib/tile.js
tools/lib/typescale.js
tools/lib/draw/iso.js
tools/lib/draw/map.js
tools/lib/draw/mark.js
tools/lib/draw/objects.js
tools/lib/draw/scene.js
tools/lib/draw/style.js
```

## 致谢

- 上游：[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

## 许可证

MIT，见 `LICENSE`。
