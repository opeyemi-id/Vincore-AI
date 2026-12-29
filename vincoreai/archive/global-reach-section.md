# Archived: Global Reach section (homepage)

Removed from `website/index.html` on 2026-12-29. The original file is in git at commit `a2809f4`; this archive holds the same code so it can be restored without git.

This file lives outside `website/`, so Vercel never serves it.

## How to restore the original section exactly

Work in `vincoreai/website/index.html`. Do the four steps together in one change. The JS in Part 4 looks for `#mapCanvas`, so if it goes back without the HTML in Part 3 the page throws an error and the scripts after it stop running.

1. **CSS.** In the `<style>` tag, find the block that starts with `/* ===== WHY VINCORE ===== */` and ends just before `/* ===== INSIGHTS ===== */`. Replace that whole block with Part 1 below.
2. **1024px media query.** In `/* ===== RESPONSIVE ===== */`, inside `@media (max-width:1024px){`, add the line from Part 2 directly after `  .dash-grid{grid-template-columns:1fr 1fr}`.
3. **HTML.** Find the section that starts with `<!-- ============ WHY VINCORE ============ -->` and ends with its `</section>`, just before `<!-- ============ INSIGHTS ============ -->`. Replace it, and the blank line after it, with Part 3 below.
4. **JS.** In the main `<script>`, paste Part 4 directly before the line `/* ===================== CURSOR GLOW ===================== */`.

Nothing else needs to change. The shared 768px rule (`.services,.dash,.why,.work,...{padding:90px 0}`), `.eyebrow`, `.sec`, `.reveal`, `DPR` and `reduceMotion` were never touched. Part 4 depends on `DPR` and `reduceMotion`, which are still defined earlier in the script.

Shortcut with git, from the repo root:

```
git show a2809f4:vincoreai/website/index.html > original-index.html
```

Then copy the same four pieces from that file.

## Part 1: CSS (original block, includes the map-only rules and the two-column .why-grid layout)

Map-only rules in this block: `.why-map`, `#mapCanvas`, `.map-caption`, `.map-caption b`. Original layout: `.why-grid`, `.why-points`, `.why-point`, `.why-ic`.

```css
/* ===== WHY / GLOBAL ===== */
.why{background:var(--white);padding:130px 0}
.why-grid{display:grid;grid-template-columns:1fr 1fr;gap:70px;align-items:center;margin-top:20px}
.why-map{position:relative;border-radius:20px;overflow:hidden;background:var(--navy-deep);min-height:420px;border:1px solid rgba(8,28,58,.15);box-shadow:0 30px 70px rgba(8,28,58,.18)}
#mapCanvas{position:absolute;inset:0;width:100%;height:100%}
.map-caption{
  position:absolute;left:20px;bottom:18px;right:20px;z-index:2;
  display:flex;align-items:center;gap:12px;flex-wrap:wrap;
  font-size:.74rem;color:rgba(214,226,248,.6);
}
.map-caption b{color:var(--cyan);font-weight:700;letter-spacing:.14em;text-transform:uppercase;font-size:.66rem}
.why-points{display:flex;flex-direction:column;gap:8px;margin-top:40px}
.why-point{
  display:flex;gap:18px;padding:22px;border-radius:16px;
  transition:background .3s,box-shadow .3s;
}
.why-point:hover{background:var(--paper);box-shadow:0 14px 38px rgba(8,28,58,.08)}
.why-ic{
  width:46px;height:46px;border-radius:12px;flex-shrink:0;
  background:linear-gradient(135deg,var(--blue),#0d2b5c);
  display:flex;align-items:center;justify-content:center;
  box-shadow:0 8px 18px rgba(33,150,243,.25);
}
.why-ic svg{width:20px;height:20px;stroke:var(--cyan);fill:none;stroke-width:1.7;stroke-linecap:round;stroke-linejoin:round}
.why-point h3{font-size:1.06rem;margin-bottom:6px}
.why-point p{font-size:.87rem;line-height:1.7;color:var(--muted)}

```

## Part 2: 1024px media query line

```css
  .why-grid{grid-template-columns:1fr}
```

## Part 3: HTML (whole original section)

```html
<!-- ============ WHY / GLOBAL ============ -->
<section class="why" id="why" data-screen-label="Global Reach">
  <div class="wrap">
    <span class="eyebrow reveal">Global Reach</span>
    <h2 class="sec reveal" data-delay="1">Serving clients across six markets</h2>

    <div class="why-grid">
      <div class="why-map reveal" data-delay="1">
        <canvas id="mapCanvas" aria-label="Global client network visualization"></canvas>
        <div class="map-caption"><b>Serving clients in</b><span>Nigeria · United States · Canada · United Kingdom · Australia · Europe</span></div>
      </div>
      <div>
        <div class="why-points">
          <div class="why-point reveal" data-delay="0">
            <span class="why-ic"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="4.5"/><circle cx="12" cy="12" r="1"/></svg></span>
            <div>
              <h3>Business-First Approach</h3>
              <p>Every engagement begins with your business objectives, not a product demo. We diagnose before we prescribe.</p>
            </div>
          </div>
          <div class="why-point reveal" data-delay="1">
            <span class="why-ic"><svg viewBox="0 0 24 24"><path d="M12 3l9 5-9 5-9-5 9-5z"/><path d="M3 13l9 5 9-5"/><path d="M3 17.5l9 5 9-5"/></svg></span>
            <div>
              <h3>Operational Depth</h3>
              <p>Our expertise covers governance, process improvement, and operational excellence. AI tooling is one part of the work.</p>
            </div>
          </div>
          <div class="why-point reveal" data-delay="2">
            <span class="why-ic"><svg viewBox="0 0 24 24"><path d="M5 19l7-14 7 14"/><path d="M8.5 13h7"/><path d="M12 19v3"/></svg></span>
            <div>
              <h3>Strategy to Implementation</h3>
              <p>We don't stop at the roadmap. We build the systems, deploy them, and embed them in how your team works, so the change outlasts the final presentation.</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

```

## Part 4: JS (WORLD MAP CANVAS block)

```js
/* ===================== WORLD MAP CANVAS ===================== */
var map = document.getElementById('mapCanvas');
var mctx = map.getContext('2d');
var mapVisible = false;
var pins = [
  {x:.22,y:.38},{x:.30,y:.52},{x:.47,y:.30},{x:.52,y:.45},
  {x:.55,y:.62},{x:.63,y:.35},{x:.72,y:.5},{x:.82,y:.62},{x:.86,y:.4}
];
function mapResize(){
  var w = map.clientWidth, h = map.clientHeight;
  map.width = w * DPR; map.height = h * DPR;
  mctx.setTransform(DPR,0,0,DPR,0,0);
}
mapResize();
window.addEventListener('resize', mapResize);
new IntersectionObserver(function(en){ mapVisible = en[0].isIntersecting; }, {threshold: 0}).observe(map);

function drawMap(t){
  var w = map.clientWidth, h = map.clientHeight;
  mctx.clearRect(0,0,w,h);
  mctx.fillStyle = 'rgba(120,160,230,0.12)';
  for (var gy = 0; gy < h; gy += 22){
    for (var gx = 0; gx < w; gx += 22){
      mctx.fillRect(gx, gy, 1.4, 1.4);
    }
  }
  for (var i = 0; i < pins.length - 1; i++){
    var a = pins[i], b = pins[i+1];
    var ax = a.x*w, ay = a.y*h, bx = b.x*w, by = b.y*h;
    mctx.strokeStyle = 'rgba(84,224,255,0.22)';
    mctx.lineWidth = 1;
    mctx.beginPath();
    mctx.moveTo(ax, ay);
    mctx.quadraticCurveTo((ax+bx)/2, Math.min(ay,by) - 46, bx, by);
    mctx.stroke();
    var pos = ((t * 0.00012) + i * 0.18) % 1;
    var qx = (1-pos)*(1-pos)*ax + 2*(1-pos)*pos*((ax+bx)/2) + pos*pos*bx;
    var qy = (1-pos)*(1-pos)*ay + 2*(1-pos)*pos*(Math.min(ay,by)-46) + pos*pos*by;
    mctx.fillStyle = 'rgba(84,224,255,0.9)';
    mctx.beginPath(); mctx.arc(qx, qy, 2, 0, Math.PI*2); mctx.fill();
  }
  for (var p = 0; p < pins.length; p++){
    var pin = pins[p];
    var px = pin.x*w, py = pin.y*h;
    var pulse = (Math.sin(t*0.002 + p*1.3) + 1)/2;
    mctx.fillStyle = 'rgba(84,224,255,' + (0.12 + pulse*0.1) + ')';
    mctx.beginPath(); mctx.arc(px, py, 8 + pulse*5, 0, Math.PI*2); mctx.fill();
    mctx.fillStyle = '#54E0FF';
    mctx.beginPath(); mctx.arc(px, py, 3, 0, Math.PI*2); mctx.fill();
  }
}
function mapLoop(t){
  if (mapVisible && !reduceMotion) drawMap(t);
  requestAnimationFrame(mapLoop);
}
if (reduceMotion) { drawMap(0); } else { requestAnimationFrame(mapLoop); }

```
