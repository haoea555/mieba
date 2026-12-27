[index.html](https://github.com/user-attachments/files/36892465/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>灭霸家族测试 · 你是哪一个？</title>
<link rel="stylesheet" href="https://miaoda.feishu.cn/fonts/css2?family=Noto+Sans+SC:wght@300;400;500;700;900&display=swap">
<style>
  *{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  :root{
    --bg:#f3ead8; --card:#fffdf8; --text:#3a2a26; --muted:#9a7f72;
    --line:rgba(138,43,43,.12); --shadow:0 16px 40px rgba(120,70,50,.16);
    --red:#8a2b2b; --gold:#b8925a; --radius:24px;
  }
  html,body{min-height:100%}
  body{
    font-family:"Noto Sans SC",-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
    color:var(--text);
    background:linear-gradient(170deg,#f6efe0 0%,#f3ead8 55%,#f1e6d2 100%);
  }
  .app{max-width:460px;margin:0 auto;min-height:100vh}
  .screen{display:none}
  .screen.active{display:block;animation:fade .34s ease both}
  .quiz,.lock,.gallery,.result{padding:22px 18px 40px}
  @keyframes fade{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}

  /* 封面 */
  .cover{min-height:100vh;display:flex;flex-direction:column;justify-content:center;gap:20px;padding:30px 2px 24px;text-align:center}
  .cover h1{font-size:32px;font-weight:900;letter-spacing:.02em;line-height:1.35;background:linear-gradient(120deg,#4a2424,var(--red) 60%,var(--gold));-webkit-background-clip:text;background-clip:text;color:transparent}
  .hero{position:relative;width:100%;border-radius:24px;overflow:hidden;border:1px solid var(--line)}
  .hero img{width:100%;display:block;aspect-ratio:1179/945;object-fit:cover}
  .cover-actions{display:flex;flex-direction:column;gap:12px}
  .primary{width:100%;padding:17px 22px;border:none;border-radius:999px;font-family:inherit;font-size:17px;font-weight:800;letter-spacing:.04em;color:#fff;background:linear-gradient(135deg,var(--red),#b84a4a 60%,var(--gold));box-shadow:0 10px 22px rgba(138,43,43,.22);cursor:pointer;transition:transform .15s}
  .primary:active{transform:scale(.98)}
  .unlock{background:none;border:none;color:var(--muted);font-size:13px;font-weight:700;cursor:pointer;font-family:inherit;text-decoration:underline}

  /* 卡片通用 */
  .card{background:var(--card);border-radius:var(--radius);padding:26px 22px;box-shadow:var(--shadow);border:1px solid var(--line);margin-bottom:16px}
  .card h3{font-size:15px;font-weight:900;margin-bottom:14px;display:flex;align-items:center;gap:9px}
  .card h3 i{width:8px;height:8px;border-radius:50%;background:linear-gradient(135deg,var(--gold),var(--red))}
  .lock-card{margin-top:30px;text-align:center}
  .lock-card h3{justify-content:center}
  #keyInput{width:100%;padding:15px 18px;border:1.5px solid var(--line);border-radius:16px;font-size:18px;letter-spacing:.3em;text-align:center;font-family:inherit;margin:14px 0 16px;outline:none}
  #keyInput:focus{border-color:var(--gold)}
  .err{color:var(--red);font-size:13px;min-height:18px;margin-bottom:8px}
  .back-link{background:none;border:none;color:var(--muted);font-size:13px;font-weight:700;cursor:pointer;font-family:inherit}

  /* 答题 */
  .quiz-top{display:flex;align-items:center;justify-content:space-between;margin-bottom:14px}
  .quiz-top .pill{display:inline-flex;align-items:center;gap:8px;font-size:12px;font-weight:700;color:var(--muted)}
  .progress-text{font-size:13px;font-weight:700;color:var(--muted)}
  .track{height:9px;border-radius:999px;background:rgba(138,43,43,.09);overflow:hidden;margin-bottom:24px}
  .track i{display:block;height:100%;border-radius:999px;background:linear-gradient(90deg,var(--gold),var(--red));transition:width .28s ease}
  .q-card{background:var(--card);border-radius:var(--radius);padding:28px 22px;box-shadow:var(--shadow);border:1px solid var(--line)}
  .q-index{display:inline-flex;padding:7px 13px;border-radius:999px;background:rgba(138,43,43,.1);color:var(--red);font-size:12px;font-weight:800;letter-spacing:.08em;margin-bottom:16px}
  .q-title{font-size:20px;line-height:1.55;font-weight:800;margin-bottom:24px}
  .opts{display:flex;flex-direction:column;gap:13px}
  .opt{display:flex;align-items:flex-start;gap:13px;width:100%;text-align:left;padding:16px;border-radius:19px;background:#fbf5ec;border:1.5px solid transparent;color:var(--text);font-size:15px;line-height:1.6;font-weight:600;font-family:inherit;cursor:pointer;transition:all .16s}
  .opt:active{transform:scale(.985)}
  .opt.sel{border-color:var(--gold);background:rgba(184,146,90,.14)}
  .opt .k{flex:0 0 28px;width:28px;height:28px;border-radius:9px;background:#fff;border:1px solid var(--line);display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:900;color:var(--red)}
  .opt.sel .k{background:var(--gold);color:#fff}
  .quiz-nav{display:flex;gap:12px;margin-top:16px}
  .quiz-nav .back{margin-top:0;flex:0 0 38%;background:transparent;color:var(--muted);font-size:14px;font-weight:700;padding:10px 4px;border:none;font-family:inherit;cursor:pointer}
  .quiz-nav .primary{flex:1;padding:15px 22px;font-size:15px}

  /* 结果 */
  .portrait{position:relative;background:var(--card);border-radius:var(--radius);overflow:hidden;box-shadow:var(--shadow);border:1px solid var(--line);margin-bottom:16px}
  .portrait img{width:100%;display:block}
  .wm{position:absolute;inset:0;pointer-events:none;opacity:.09;z-index:2;background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='240' height='130'><text x='14' y='78' transform='rotate(-20 120 65)' font-size='17' fill='%238a2b2b' font-family='sans-serif'>灭霸家族测试</text></svg>");background-repeat:repeat}
  .r-head{position:relative;z-index:3;padding:20px 22px 4px;text-align:center}
  .r-name{font-size:26px;font-weight:900;letter-spacing:.02em}
  .r-relation{font-size:13px;font-weight:700;color:var(--muted);letter-spacing:.14em;margin-top:5px}
  .r-slogan{font-size:15px;font-weight:800;text-align:center;margin:12px 22px 0;line-height:1.7;color:var(--red)}
  .card p{font-size:15px;line-height:1.85;color:#4a3a34}
  .tags{display:flex;flex-wrap:wrap;gap:9px;margin-top:14px}
  .tags span{font-size:12.5px;padding:7px 13px;border-radius:999px;background:#fbf1e6;color:var(--red);font-weight:700}
  .note{font-size:14px;line-height:1.8;color:#5b4842}
  .match{display:flex;align-items:center;gap:10px;margin-top:14px}
  .match .bar{flex:1;height:9px;border-radius:999px;background:#f1e6d2;overflow:hidden}
  .match .bar i{display:block;height:100%;border-radius:999px;background:linear-gradient(90deg,var(--gold),var(--red))}
  .match .pct{font-size:13px;font-weight:800;color:var(--red)}
  .footer-actions{margin-top:8px;display:flex;flex-direction:column;gap:12px}
  .secondary{width:100%;padding:16px 22px;border:1.5px solid var(--gold);border-radius:999px;font-family:inherit;font-size:16px;font-weight:800;letter-spacing:.04em;color:var(--red);background:var(--card);cursor:pointer;transition:transform .15s}
  .secondary:active{transform:scale(.98)}
  .secondary:disabled{opacity:.6}

  /* 画廊 */
  .g-list{display:flex;flex-direction:column;gap:18px}
  .g-card{background:var(--card);border-radius:var(--radius);overflow:hidden;box-shadow:var(--shadow);border:1px solid var(--line)}
  .g-card .g-top{display:flex;gap:14px;padding:16px}
  .g-card .g-top img{width:92px;aspect-ratio:3/4;object-fit:cover;border-radius:13px;flex:0 0 92px}
  .g-card .g-info{flex:1}
  .g-card .g-name{font-size:18px;font-weight:900}
  .g-card .g-relation{font-size:12px;color:var(--muted);font-weight:700;margin:3px 0 8px}
  .g-card .g-slogan{font-size:13.5px;line-height:1.6;color:#4a3a34}
  .g-card .g-body{padding:0 16px 16px}
  .g-card .g-traits{font-size:13.5px;line-height:1.75;color:#4a3a34}
</style>
</head>
<body>
<div class="app">

  <!-- 封面 -->
  <section id="cover" class="screen active">
    <div class="cover">
      <h1>灭霸家族测试<br>你是哪一个？</h1>
      <div class="hero"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/NL6DbCsSeoMFFSxyXrWc9XF0noc" alt="灭霸全家福"></div>
      <div class="cover-actions">
        <button class="primary" onclick="startQuiz()">开始测试</button>
        <button class="unlock" onclick="openLock()">🔑 输入密钥查看全部结果</button>
      </div>
    </div>
  </section>

  <!-- 密钥 -->
  <section id="lock" class="screen">
    <div class="card lock-card">
      <h3><i></i>输入密钥</h3>
      <input id="keyInput" type="password" inputmode="numeric" placeholder="····" onkeydown="if(event.key==='Enter')tryUnlock()">
      <button class="primary" onclick="tryUnlock()">解锁</button>
      <p class="err" id="keyErr"></p>
      <button class="back-link" onclick="showView('cover')">← 返回</button>
    </div>
  </section>

  <!-- 全结果画廊 -->
  <section id="gallery" class="screen">
    <div class="quiz-top">
      <span class="pill"><i></i>全部结果</span>
      <button class="back-link" onclick="showView('cover')">← 返回</button>
    </div>
    <div class="g-list" id="galleryBox"></div>
  </section>

  <!-- 答题 -->
  <section id="quiz" class="screen">
    <div class="quiz-top">
      <span class="pill"><i></i>家族成员匹配</span>
      <span class="progress-text" id="progressText">1 / 10</span>
    </div>
    <div class="track"><i id="trackFill"></i></div>
    <div class="q-card">
      <span class="q-index" id="qIndex">QUESTION 01</span>
      <h2 class="q-title" id="qTitle"></h2>
      <div class="opts" id="optsBox"></div>
    </div>
    <div class="quiz-nav">
      <button class="back" id="backBtn" onclick="prevQ()">← 返回上一题</button>
      <button class="primary" id="nextBtn" onclick="nextQ()">下一题</button>
    </div>
  </section>

  <!-- 结果 -->
  <section id="result" class="screen">
    <div id="exportCard">
      <div class="portrait">
        <img id="rImg" src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/FyAzbup74o7JFyxHYuxces48nsf" alt="家族成员肖像" crossorigin="anonymous">
        <div class="wm"></div>
        <div class="r-head">
          <div class="r-name" id="rName"></div>
          <div class="r-relation" id="rRelation"></div>
          <div class="r-slogan" id="rSlogan"></div>
        </div>
      </div>

      <div class="card">
        <h3><i></i>人格特质</h3>
        <p id="rTraits"></p>
        <div class="match">
          <div class="bar"><i id="rBar"></i></div>
          <span class="pct" id="rPct"></span>
        </div>
        <div class="tags" id="rTags"></div>
      </div>

      <div class="card">
        <h3><i></i>相处提示</h3>
        <p class="note" id="rNote"></p>
      </div>
    </div>

    <div class="footer-actions">
      <button class="primary" onclick="startQuiz()">重新测一次</button>
      <button class="secondary" id="exportBtn" onclick="exportLong()">📷 保存结果长图</button>
    </div>
  </section>

</div>

<script src="https://fastly.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>
<script>
const KEY = "8686";

/* ============ 12 位家族成员 ============ */
const TYPES = {
  mieba:{name:"灭霸",relation:"本人",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/FyAzbup74o7JFyxHYuxces48nsf",
    slogan:"霸气果决，一出场就是主场",
    traits:"天生的领头者，习惯掌控全局，遇事不慌、敢拍板；气场强，对认定的人极度护短；独立强大，也习惯了独自承担。",
    note:"优势是决断和担当，要留意别把强势变成压迫，偶尔也可以让人靠近。",
    tags:["霸气","果决","护短","掌控"]},
  guodong:{name:"灭国栋",relation:"爷爷",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/DXqzbSwFQoKSB6xU7LAcHEU3nIh",
    slogan:"老成持重，家族里的定海神针",
    traits:"阅历深厚，话不多但分量足；遇事沉稳，不轻易外露情绪；讲规矩、重体面，是晚辈眼里威严又可靠的长辈。",
    note:"稳重是你的底气，也可以试着把柔软和关心说出来，别让距离感挡住家人。",
    tags:["沉稳","威严","持重","可靠"]},
  jianguo:{name:"灭建国",relation:"爸爸",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/R8UqbLGG7o7WkIx24L8cM127ncp",
    slogan:"硬朗正直，家里那根顶梁柱",
    traits:"话少能干，习惯把责任扛在自己肩上；做事踏实，不夸口、讲实际；对家人的爱藏在行动里，不擅长说软话。",
    note:"默默付出很值得被看见，偶尔表达关心和示弱，家人会更懂你。",
    tags:["正直","能干","担当","踏实"]},
  guifen:{name:"灭桂芬",relation:"妈妈",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/VadKbnCJzoN1RRxgAQKceaahnUS",
    slogan:"温柔絮叨，把全家放在心上",
    traits:"细心顾家，衣食住行都替人想到；共情力强，很在意家人情绪；刀子嘴豆腐心，嘴上念叨，心里最软。",
    note:"体贴是你的温暖，记得别把所有委屈自己接住，也要照顾自己的感受。",
    tags:["温柔","细心","顾家","共情"]},
  cuihua:{name:"灭翠花",relation:"奶奶",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/OHGBbxrN8oBCxixX3ijccUzbn9d",
    slogan:"慈祥宽厚，爱张罗一家人的日子",
    traits:"随和慈爱，不挑理、不记仇；喜欢热闹，主动照顾身边每个人；心态豁达，是家里缓和气氛的人。",
    note:"宽厚让人舒服，也要留些精力给自己，不必事事都围着别人转。",
    tags:["慈祥","宽厚","随和","热心"]},
  daqi:{name:"灭大器",relation:"哥哥",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/CtJybXyhBo5AtfxBcnHcuJQonbf",
    slogan:"强势护短，天生会保护家里人",
    traits:"领头担当，遇事往前站；保护欲强，见不得自己人受委屈；性格直接，不绕弯子，讲义气。",
    note:"护短是你的底气，注意沟通方式别太强硬，给别人表达空间。",
    tags:["强势","护短","担当","直接"]},
  caixia:{name:"灭彩霞",relation:"外婆",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/Vj9Ab6ldVokIgcxs7JKcYKcQnme",
    slogan:"爽朗热心，走到哪儿都是笑声",
    traits:"亲切唠叨，爱笑爱热闹；热心肠，谁有事都愿意搭把手；情绪外放，很容易让人亲近。",
    note:"热情是你的魅力，别替别人操心太多，先顾好自己的节奏。",
    tags:["爽朗","热心","亲切","爱笑"]},
  goudan:{name:"灭狗蛋",relation:"堂弟",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/LG2pbgFicoTnNuxSCD4c31EbnEh",
    slogan:"憨厚贪玩，直来直去没心眼",
    traits:"脑子活、爱热闹，跟谁都能玩到一起；性格直爽，不记仇；有点憨厚，心思单纯，容易相信人。",
    note:"实在是你的可爱，遇事多留个心眼，别被人占便宜。",
    tags:["憨厚","直爽","贪玩","单纯"]},
  dachun:{name:"灭大春",relation:"堂姐",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/ITuob5odtoO0s4xQjtRcrYQCnsc",
    slogan:"干练利落，要强又有主见",
    traits:"做事干脆，不服输；有主见，关键时刻能拿主意；性格要强，对自己和身边人都有要求。",
    note:"干练让人信赖，适当放松下来，不必事事都争个高低。",
    tags:["干练","要强","主见","利落"]},
  gousheng:{name:"灭狗剩",relation:"堂哥",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/CoDobXZ2woD8Ayxc6TfcNQkentW",
    slogan:"松弛随和，天生的开心果",
    traits:"大大咧咧，爱开玩笑；不纠结、不计较，跟谁都处得来；心态放松，是聚会里活跃气氛的人。",
    note:"随和是你的长处，遇到正事也要有主见，别什么都随便。",
    tags:["松弛","随和","开朗","大度"]},
  zihan:{name:"灭子涵",relation:"妹妹",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/EzSrbGAmzomabxxvhZ6cZxnTn5e",
    slogan:"文静内敛，心思细得很",
    traits:"敏感细腻，善于观察；习惯把情绪藏在心里，不多话；内心丰富，对待亲近的人很体贴。",
    note:"细腻是你的温柔，学会把不安说出来，别一个人默默消化委屈。",
    tags:["文静","细腻","内敛","敏感"]},
  fugui:{name:"灭富贵",relation:"外公",img:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/Mts6bYIH0oOTd1xG4SDcIU1dnSe",
    slogan:"沉稳内敛，不怒自威的阅历派",
    traits:"话少而有分量，看透不说透；情绪内敛，不轻易表露；阅历深，看人看事都很稳。",
    note:"深沉是你的修养，偶尔敞开一点，身边人才知道怎么靠近你。",
    tags:["沉稳","内敛","深沉","稳重"]}
};
/* 同分优先级：高到低 */
const PRIORITY = ["mieba","guodong","jianguo","guifen","cuihua","daqi","caixia","goudan","dachun","gousheng","zihan","fugui"];

const QUESTIONS = [
  {q:"家族聚餐时，你通常是？",opts:[
    {t:"坐在主位，安排大家怎么坐、怎么吃",f:"mieba"},
    {t:"里里外外帮忙张罗、照顾每个人",f:"cuihua"},
    {t:"安静坐在角落，听大家聊天",f:"zihan"},
    {t:"跟兄弟打闹说笑，活跃气氛",f:"gousheng"}]},
  {q:"和人产生矛盾时，你更像？",opts:[
    {t:"压着场面，这事我说了算",f:"daqi"},
    {t:"各让一步，和和气气就好",f:"guifen"},
    {t:"心里记下，不轻易说出口",f:"zihan"},
    {t:"吵完就忘，根本不记仇",f:"goudan"}]},
  {q:"你照顾家人的方式更接近？",opts:[
    {t:"替你们把路都铺好",f:"jianguo"},
    {t:"衣食住行都安排得妥妥帖帖",f:"guifen"},
    {t:"默默守着，话不多",f:"fugui"},
    {t:"嘴上损你，遇事一定护着你",f:"dachun"}]},
  {q:"压力大的时候，你会？",opts:[
    {t:"自己扛，不外露脆弱",f:"guodong"},
    {t:"找家里人说说话、透透气",f:"caixia"},
    {t:"一个人闷着慢慢消化",f:"zihan"},
    {t:"找点乐子转移注意力",f:"gousheng"}]},
  {q:"聚会或群聊里，你的位置是？",opts:[
    {t:"话题中心，大家都听我的",f:"mieba"},
    {t:"调和气氛，照顾到每个人",f:"caixia"},
    {t:"旁听，被问到才开口",f:"fugui"},
    {t:"插科打诨，把场子带热",f:"goudan"}]},
  {q:"你的做事风格更接近？",opts:[
    {t:"果断干脆，雷厉风行",f:"dachun"},
    {t:"稳妥踏实，一步一步来",f:"jianguo"},
    {t:"看场合，不想惹别人不快",f:"cuihua"},
    {t:"凭直觉，不太按规矩来",f:"gousheng"}]},
  {q:"别人评价你，最常听到哪句？",opts:[
    {t:"气场强，不好惹",f:"mieba"},
    {t:"成熟稳重，靠得住",f:"guodong"},
    {t:"细心体贴，暖乎乎的",f:"guifen"},
    {t:"随和好相处，没架子",f:"gousheng"}]},
  {q:"被人误会了，你会？",opts:[
    {t:"当面澄清，绝不憋屈",f:"daqi"},
    {t:"清者自清，懒得去争",f:"fugui"},
    {t:"委屈，但不太会辩解",f:"guodong"},
    {t:"打个哈哈，这事就翻篇",f:"goudan"}]},
  {q:"你最看重的家庭关系是？",opts:[
    {t:"话语权和被需要感",f:"daqi"},
    {t:"安稳踏实，互相扶持",f:"jianguo"},
    {t:"被惦记、被稳稳偏爱",f:"caixia"},
    {t:"按自己的方式来，少被管束",f:"dachun"}]},
  {q:"对未来，你更想要哪种生活？",opts:[
    {t:"掌控感和地位成就",f:"mieba"},
    {t:"一大家子安康和睦",f:"cuihua"},
    {t:"安稳平淡的小日子",f:"guifen"},
    {t:"自由自在，不受束缚",f:"zihan"}]}
];

/* ============ 状态 ============ */
let current=0;
let answers=new Array(QUESTIONS.length).fill(-1);
const $=id=>document.getElementById(id);

/* 全结果画廊 */
function renderGallery(){
  const box=$("galleryBox"); box.innerHTML="";
  PRIORITY.forEach(k=>{
    const d=TYPES[k];
    const el=document.createElement("div"); el.className="g-card";
    el.innerHTML=
      '<div class="g-top">'+
        '<img src="'+d.img+'" alt="'+d.name+'">'+
        '<div class="g-info"><div class="g-name">'+d.name+'</div><div class="g-relation">'+d.relation+'</div><div class="g-slogan">'+d.slogan+'</div></div>'+
      '</div>'+
      '<div class="g-body"><div class="g-traits">'+d.traits+'</div></div>';
    box.appendChild(el);
  });
}

function showView(id){
  document.querySelectorAll(".screen").forEach(v=>v.classList.remove("active"));
  $(id).classList.add("active");
}
function openLock(){ $("keyErr").textContent=""; $("keyInput").value=""; showView("lock"); }
function tryUnlock(){
  if(($("keyInput").value||"").trim()===KEY){ renderGallery(); showView("gallery"); }
  else{ $("keyErr").textContent="密钥不正确，请重试"; }
}
function startQuiz(){ current=0; answers=new Array(QUESTIONS.length).fill(-1); renderQ(); showView("quiz"); }

function renderQ(){
  const item=QUESTIONS[current];
  $("progressText").textContent=(current+1)+" / "+QUESTIONS.length;
  $("trackFill").style.width=((current+1)/QUESTIONS.length*100)+"%";
  $("qTitle").textContent=item.q;
  $("qIndex").textContent="QUESTION "+String(current+1).padStart(2,"0");
  const box=$("optsBox"); box.innerHTML="";
  const keys=["A","B","C","D"];
  item.opts.forEach((o,i)=>{
    const b=document.createElement("button");
    b.className="opt"+(answers[current]===i?" sel":"");
    b.innerHTML='<span class="k">'+keys[i]+'</span>'+o.t;
    b.onclick=()=>{answers[current]=i;renderQ();};
    box.appendChild(b);
  });
  $("backBtn").style.visibility=current===0?"hidden":"visible";
  $("nextBtn").textContent=current===QUESTIONS.length-1?"查看结果":"下一题";
}
function prevQ(){ if(current>0){current--;renderQ();} }
function nextQ(){
  if(answers[current]===-1){return;}
  if(current<QUESTIONS.length-1){current++;renderQ();}
  else finish();
}

function finish(){
  const scores={}; PRIORITY.forEach(k=>scores[k]=0);
  QUESTIONS.forEach((item,qi)=>{ scores[item.opts[answers[qi]].f]+=1; });
  /* 找最高分；同分按优先级（隐藏逻辑，不展示） */
  let best=null,bestScore=-1;
  PRIORITY.forEach(k=>{ if(scores[k]>bestScore){bestScore=scores[k];best=k;} });
  const d=TYPES[best];
  const maxScore=QUESTIONS.length;
  const pct=Math.round(bestScore/maxScore*100);

  $("rImg").src=d.img;
  $("rName").textContent=d.name;
  $("rRelation").textContent=d.relation;
  $("rSlogan").textContent=d.slogan;
  $("rTraits").textContent=d.traits;
  $("rNote").textContent=d.note;
  $("rTags").innerHTML=d.tags.map(t=>"<span>"+t+"</span>").join("");
  $("rBar").style.width=pct+"%";
  $("rPct").textContent="匹配 "+pct+"%";
  showView("result");
}

async function exportLong(){
  const btn=$("exportBtn");
  const node=$("exportCard");
  btn.disabled=true; btn.textContent="生成中…";
  try{
    const canvas=await html2canvas(node,{useCORS:true,backgroundColor:"#f3ead8",scale:2,logging:false,scrollY:0});
    const link=document.createElement("a");
    link.download="灭霸家族-"+$("rName").textContent+".png";
    link.href=canvas.toDataURL("image/png");
    document.body.appendChild(link); link.click(); link.remove();
  }catch(e){
    alert("长图生成失败，可直接截图保存");
  }
  btn.disabled=false; btn.textContent="📷 保存结果长图";
}
</script>
</body>
</html>
