# HowToChessByMB
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Справочник по правилам шахмат: от устройства доски до окончания партии.">
<title>CHESS / Справочник правил</title>
<style>
:root{--bg:#f4f4f1;--paper:#fff;--ink:#111;--muted:#686868;--line:#d7d7d2;--dark:#171717}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font-family:Georgia,"Times New Roman",serif;min-height:100vh}
body:before{content:"♞";position:fixed;right:-4vw;bottom:-17vw;font-family:Georgia,serif;font-size:48vw;line-height:1;color:#000;opacity:.025;pointer-events:none;z-index:-1}
header{background:var(--dark);color:#fff;padding:23px clamp(18px,5vw,70px);display:flex;align-items:center;justify-content:space-between;gap:20px}
.brand{font:700 13px/1.2 Arial,sans-serif;letter-spacing:.28em}
.brand span{display:block;color:#aaa;font-weight:400;letter-spacing:.16em;margin-top:7px}
.header-note{font:11px Arial,sans-serif;letter-spacing:.14em;color:#aaa;text-transform:uppercase}
.shell{max-width:1280px;margin:0 auto;padding:34px clamp(16px,4vw,54px) 60px;display:grid;grid-template-columns:245px minmax(0,1fr);gap:28px}
nav{align-self:start;position:sticky;top:18px;background:var(--paper);border:1px solid var(--line);padding:20px 16px;max-height:calc(100vh - 36px);overflow:auto}
.nav-title{font:700 10px Arial,sans-serif;letter-spacing:.2em;color:var(--muted);margin:0 0 16px}
.nav-group{margin:0 0 18px}
.nav-group h3{font:700 11px Arial,sans-serif;letter-spacing:.12em;text-transform:uppercase;margin:0 0 7px;color:#777}
.nav-link{display:block;width:100%;text-align:left;border:0;background:none;padding:6px 8px;color:#333;font:13px/1.35 Arial,sans-serif;cursor:pointer;border-left:2px solid transparent}
.nav-link:hover,.nav-link.active{background:#f0f0ed;border-left-color:#111;color:#000}
main{min-width:0}
.topline{display:flex;justify-content:space-between;align-items:center;gap:15px;margin:0 0 13px;font:11px Arial,sans-serif;letter-spacing:.12em;color:var(--muted);text-transform:uppercase}
.progress{height:3px;background:#ddd;margin-bottom:18px}
.progress>div{height:100%;background:#111;width:0;transition:width .25s}
.page{background:var(--paper);border:1px solid var(--line);min-height:590px;padding:clamp(25px,5vw,65px);position:relative;box-shadow:0 12px 35px #00000008;overflow:hidden}
.page:after{content:"♜";position:absolute;right:22px;top:8px;font-size:clamp(80px,13vw,150px);line-height:1;color:#000;opacity:.035;pointer-events:none}
.eyebrow{font:700 10px Arial,sans-serif;letter-spacing:.22em;text-transform:uppercase;color:#777;margin-bottom:22px}
h1{font-size:clamp(32px,5vw,58px);line-height:1.04;letter-spacing:-.035em;margin:0 0 22px;max-width:760px}
h2{font-size:clamp(23px,3vw,32px);line-height:1.15;margin:34px 0 12px}
p{font-size:17px;line-height:1.78;color:#292929;max-width:760px;margin:0 0 17px}
.lead{font-size:20px;line-height:1.65;color:#333}
.rule{border-top:1px solid var(--line);margin:28px 0}
.note{border-left:3px solid #111;padding:12px 17px;margin:24px 0;background:#f5f5f2;max-width:760px}
.note strong{font:700 10px Arial,sans-serif;letter-spacing:.16em;text-transform:uppercase;display:block;margin-bottom:7px}
.note p{font-size:15px;margin:0;line-height:1.65}
ul,ol{padding-left:23px;max-width:740px}
li{font-size:16px;line-height:1.7;margin:7px 0}
.diagram{display:inline-grid;grid-template-columns:repeat(8,32px);border:1px solid #111;margin:14px 0 22px}
.diagram span{width:32px;height:32px;display:grid;place-items:center;font:22px Georgia}
.diagram span:nth-child(16n + 1),.diagram span:nth-child(16n + 3),.diagram span:nth-child(16n + 5),.diagram span:nth-child(16n + 7),.diagram span:nth-child(16n + 10),.diagram span:nth-child(16n + 12),.diagram span:nth-child(16n + 14),.diagram span:nth-child(16n + 16){background:#222;color:#fff}
.diagram span:nth-child(16n + 2),.diagram span:nth-child(16n + 4),.diagram span:nth-child(16n + 6),.diagram span:nth-child(16n + 8),.diagram span:nth-child(16n + 9),.diagram span:nth-child(16n + 11),.diagram span:nth-child(16n + 13),.diagram span:nth-child(16n + 15){background:#fff;color:#111}
.controls{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:18px}
button{font:700 11px Arial,sans-serif;letter-spacing:.13em;text-transform:uppercase;border:1px solid #111;background:#111;color:#fff;padding:14px 19px;cursor:pointer;transition:.15s}
button:hover{background:#fff;color:#111}
button:disabled{opacity:.28;cursor:not-allowed}
button.secondary{background:transparent;color:#111}
button.secondary:hover{background:#111;color:#fff}
.page-count{font:12px Arial,sans-serif;color:#666;white-space:nowrap}
.footer{margin-top:22px;display:flex;justify-content:space-between;gap:15px;color:#777;font:10px Arial,sans-serif;letter-spacing:.12em;text-transform:uppercase}
kbd{font:11px Arial,sans-serif;border:1px solid #bbb;padding:3px 6px;background:#f5f5f5}
@media(max-width:800px){.shell{grid-template-columns:1fr;padding-top:18px}nav{position:relative;top:auto;max-height:none;display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}.nav-title{grid-column:1/-1;margin-bottom:0}.nav-group{margin-bottom:4px}.page{min-height:520px}.header-note{display:none}}
@media(max-width:480px){nav{grid-template-columns:1fr 1fr}.page{padding:25px 21px;min-height:560px}.controls button{padding:13px 12px;font-size:10px}.lead{font-size:18px}p{font-size:16px}}
</style>
</head>
<body>
<header>
  <div class="brand">CHESS / FIELD GUIDE<span>СПРАВОЧНИК ПРАВИЛ И ПРАКТИКИ</span></div>
  <div class="header-note">Издание 01 · Основы игры</div>
</header>
<div class="shell">
  <nav id="navigation" aria-label="Содержание">
    <div class="nav-title">Содержание документа</div>
  </nav>
  <main>
    <div class="topline"><span id="sectionName">Введение</span><span>Правила / 2026</span></div>
    <div class="progress"><div id="progressBar"></div></div>
    <article class="page" id="page" aria-live="polite"></article>
    <div class="controls">
      <button class="secondary" id="prev">← Назад</button>
      <span class="page-count" id="pageCount">01 / 24</span>
      <button id="next">Далее →</button>
    </div>
    <div class="footer"><span>CHESS / FIELD GUIDE</span><span>Листайте кнопками или клавишами ← →</span></div>
  </main>
</div>
<script>
const sections = [
{title:"Введение",pages:[
["Шахматы: порядок и логика","Шахматы — настольная игра для двух участников, в которой каждый ход подчинён установленным правилам. Цель партии заключается не в физическом уничтожении фигур соперника, а в создании положения, при котором его король находится под шахом и не имеет ни одного допустимого способа избежать угрозы.","Настоящий справочник последовательно рассматривает оборудование, расстановку, движение фигур, специальные правила и завершение партии. Материал рассчитан на самостоятельное чтение и может использоваться как краткое руководство перед первой партией."],
["Что входит в комплект","Стандартный комплект включает шахматную доску и 32 фигуры: по 16 белых и чёрных. У каждого участника имеются король, ферзь, две ладьи, два слона, два коня и восемь пешек.","Для обычной игры достаточно доски с 64 клетками, расположенными в восемь рядов и восемь линий. Часы и бланк для записи ходов применяются по необходимости, прежде всего в организованных партиях."],
["Принцип игры","Игроки ходят по очереди. Белые делают первый ход, после чего стороны перемещают по одной фигуре за ход, за исключением отдельных ситуаций, предусмотренных правилами.","Нельзя сделать ход, после которого собственный король останется под шахом или окажется под атакой. Это ограничение является основой легальности всех перемещений."]
]},
{title:"Доска и начальная позиция",pages:[
["Ориентация доски","Перед началом партии доску располагают так, чтобы ближайшая к каждому игроку угловая клетка справа была светлой. Это базовая проверка правильной ориентации.","Линии обозначаются буквами от a до h, ряды — цифрами от 1 до 8. Каждая клетка получает координату, например e4 или b7. Вертикальные линии называются вертикалями, горизонтальные — горизонталями, а диагональные последовательности — диагоналями."],
["Расстановка фигур","В начале партии белые фигуры занимают первый ряд, чёрные — восьмой. Ладьи располагаются в углах, рядом с ними — кони, затем слоны. Ферзь ставится на клетку собственного цвета, а король занимает оставшуюся центральную клетку.","Перед фигурами располагаются восемь пешек. У белых они стоят на втором ряду, у чёрных — на седьмом. Если ферзь оказался на клетке противоположного цвета, расстановку следует проверить."],
["Проверка перед стартом","После расстановки у каждой стороны должно быть по одному королю и ферзю, по две ладьи, два слона, два коня и восемь пешек. Фигуры должны стоять напротив друг друга в зеркальном порядке.","Белые начинают партию. Игроки могут заранее договориться о том, кто играет белыми, либо определить цвет случайным способом."]
]},
{title:"Движение фигур",pages:[
["Король","Король перемещается на одну клетку в любом направлении: по вертикали, горизонтали или диагонали. При этом он не может переходить на клетку, атакуемую фигурой соперника.","Король — центральная фигура партии. Его нельзя оставлять под шахом, поэтому любой ход проверяется с учётом безопасности короля. Короли не могут стоять на соседних клетках."],
["Ферзь","Ферзь перемещается на любое количество свободных клеток по вертикали, горизонтали или диагонали. По характеру движения он объединяет возможности ладьи и слона.","Ферзь не может перепрыгивать через другие фигуры. Если на пути находится своя фигура, движение в этом направлении прекращается. Фигуру соперника можно взять, заняв её клетку."],
["Ладья","Ладья движется на любое количество свободных клеток по вертикали или горизонтали. Диагональное движение для неё не предусмотрено.","Ладья особенно эффективна на открытых линиях, где между ней и целью нет пешек или фигур. В начале партии ладьи обычно ограничены собственными фигурами."],
["Слон","Слон перемещается на любое количество свободных клеток по диагонали. Он остаётся на клетках одного цвета на протяжении всей партии.","У каждого игрока есть светлопольный и темнопольный слон. Слон не перепрыгивает через фигуры и может взять фигуру соперника, если та находится на доступной диагонали."],
["Конь","Конь перемещается буквой «Г»: на две клетки по вертикали или горизонтали, а затем на одну клетку перпендикулярно этому направлению. Это единственная фигура, способная перепрыгивать через другие фигуры.","Конь может атаковать фигуру, даже если между ними стоят другие фигуры. Его возможные пункты назначения зависят от положения на доске и не ограничиваются свободным коридором."],
["Пешка","Пешка обычно движется на одну клетку вперёд. Из начального положения она вправе продвинуться на одну или две клетки, если обе клетки свободны.","Пешка берёт фигуры соперника по диагонали на одну клетку вперёд. Прямо перед собой она брать фигуры не может. Белые движутся к восьмому ряду, чёрные — к первому."]
]},
{title:"Взятие и специальные правила",pages:[
["Взятие фигуры","Если фигура перемещается на клетку, занятую фигурой соперника, последняя снимается с доски. Такая операция называется взятием. Свои фигуры занимать одной другой своей фигурой не могут.","Взятие не является обязательным: игрок вправе выбрать любой другой законный ход. Исключения из обычной схемы взятия предусмотрены для взятия на проходе и превращения пешки."],
["Взятие на проходе","Взятие на проходе возможно, когда пешка соперника из начального положения перемещается сразу на две клетки и проходит через клетку, атакуемую вашей пешкой. Ваша пешка может взять её так, как если бы та переместилась только на одну клетку.","Право на такое взятие действует исключительно непосредственно следующим ходом. Если игрок выбирает другой ход, возможность исчезает. Это правило применяется только к пешкам."],
["Превращение пешки","Когда пешка достигает последнего ряда, она немедленно превращается в ферзя, ладью, слона или коня того же цвета. Выбор не зависит от того, какие фигуры уже были взяты.","Чаще всего выбирают ферзя, поскольку он обладает наибольшей мобильностью. Однако в отдельных позициях превращение в коня, ладью или слона может быть выгоднее. Превращение обязательно и не может быть отложено."],
["Рокировка","Рокировка — специальный ход короля и одной из ладей. Король перемещается на две клетки в сторону ладьи, а ладья занимает клетку рядом с королём с противоположной стороны.","Рокировка возможна только при соблюдении всех условий: король и выбранная ладья ранее не ходили; между ними нет фигур; король не находится под шахом; клетки, через которые проходит король и на которую он встаёт, не атакованы соперником.","Рокировка бывает короткой — в сторону королевского фланга — и длинной, в сторону ферзевого фланга. Нельзя рокировать через шах или из-под шаха."]
]},
{title:"Шах и завершение партии",pages:[
["Понятие шаха","Шах возникает, когда король атакован одной или несколькими фигурами соперника. Игрок обязан немедленно устранить угрозу. Оставлять короля под шахом после собственного хода запрещено.","Существует три основных способа защиты: переместить короля на безопасную клетку, взять атакующую фигуру или перекрыть линию атаки другой фигурой. Последний способ применим не ко всем шахам, например коневую атаку перекрыть нельзя."],
["Мат","Мат — положение, при котором король находится под шахом и игрок не располагает ни одним законным способом устранить угрозу. Партия немедленно завершается победой стороны, поставившей мат.","Мат не обязательно сопровождается взятием короля. В шахматах король не снимается с доски: партия заканчивается в момент, когда мат установлен."],
["Пат","Пат возникает, когда у игрока нет ни одного законного хода, но его король при этом не находится под шахом. Партия заканчивается вничью.","Пат отличается от мата именно отсутствием шаха. Поэтому даже значительное материальное преимущество не гарантирует победу, если сопернику не оставлено допустимых ходов."],
["Другие варианты ничьей","Партия может завершиться вничью по соглашению игроков, при троекратном повторении позиции с возможностью заявить ничью, по правилу пяти повторений автоматически, а также по правилам 50 и 75 ходов.","Правило 50 ходов позволяет игроку заявить ничью, если последние 50 ходов каждой стороны прошли без движения пешки и без взятия. По правилу 75 ходов партия автоматически заканчивается вничью при тех же условиях, если последний ход не поставил мат.","Ничья также возможна, если на доске нет достаточного материала для постановки мата, например король против короля."]
]},
{title:"Порядок партии и этикет",pages:[
["Первый ход и очередность","Первый ход всегда принадлежит белым. После него участники делают ходы по очереди. Пропускать ход или выполнять два обычных хода подряд нельзя.","Если игрок коснулся фигуры с намерением сделать ход, в официальной игре действует правило «тронул — ходи», если существует законный ход этой фигурой. Прикосновение к фигуре соперника может обязывать взять её, если это законно."],
["Часы и контроль времени","Шахматные часы состоят из двух связанных таймеров. После выполнения хода игрок нажимает свою кнопку, запуская отсчёт времени соперника.","Контроль времени может быть классическим, быстрым или блиц. В некоторых форматах применяется добавление нескольких секунд после каждого хода. Точные условия определяются регламентом конкретной партии."],
["Запись ходов","В шахматной нотации фигуры обозначаются буквами: Кр — король, Ф — ферзь, Л — ладья, С — слон, К — конь. Пешка обычно записывается без буквы фигуры. В международной записи часто используются K, Q, R, B, N.","Пример: 1. e4 e5 2. Кf3 Кc6. Число обозначает номер хода, запись до него — ход белых, после — ход чёрных. Символ «x» обозначает взятие, «+» — шах, «#» — мат."],
["Краткий регламент первой партии","Перед началом следует проверить ориентацию доски, расстановку фигур и договорённость о цветах. Затем белые делают первый ход. В течение партии участники соблюдают очередность и следят за безопасностью собственных королей.","При возникновении спорной ситуации рекомендуется остановить игру и свериться с соответствующим разделом справочника. Для дружеской партии важнее корректно восстановить позицию и продолжить игру, чем спорить о формулировках."]
]},
{title:"Памятка",pages:[
["Контрольный список","Перед ходом полезно проверить три обстоятельства: не оставляет ли он собственного короля под шахом; не подвергается ли фигура немедленному взятию; не создаёт ли ход угрозу, которую соперник сможет использовать.","Перед завершением партии следует убедиться, что положение действительно является матом, патом или иным основанием для ничьей. Простого отсутствия ходов недостаточно: необходимо проверить, находится ли король под шахом."],
["Словарь основных терминов","Шах — атака на короля. Мат — шах, от которого нет защиты. Пат — отсутствие законных ходов без шаха. Рокировка — специальный совместный ход короля и ладьи. Превращение — замена пешки другой фигурой на последнем ряду.","Вертикаль — линия клеток от первого до восьмого ряда. Горизонталь — линия от a до h. Диагональ — линия клеток одного цвета. Дебют — начальная стадия партии, миттельшпиль — середина, эндшпиль — заключительная стадия."],
["Заключение","Шахматы строятся на ограниченном наборе правил, но допускают огромное количество различных позиций. Понимание движения фигур и условий завершения партии позволяет играть уверенно, не прибегая к запоминанию сложных комбинаций.","Для первой партии достаточно держать справочник под рукой и обращаться к нужному разделу по мере необходимости. Со временем большинство правил станет привычным, а внимание можно будет уделять уже планированию и тактике."]
]}
];

const pages=[];
sections.forEach((section,si)=>section.pages.forEach((page,pi)=>pages.push({section:section.title,sectionIndex:si,title:page[0],paragraphs:page.slice(1)})));
let current=0;
const nav=document.getElementById('navigation');
const pageEl=document.getElementById('page');
const prev=document.getElementById('prev');
const next=document.getElementById('next');
const pageCount=document.getElementById('pageCount');
const progress=document.getElementById('progressBar');
const sectionName=document.getElementById('sectionName');

function buildNavigation(){
  sections.forEach((section,si)=>{
    const group=document.createElement('div');group.className='nav-group';
    const heading=document.createElement('h3');heading.textContent=section.title;group.appendChild(heading);
    section.pages.forEach((p,pi)=>{
      const index=sections.slice(0,si).reduce((n,s)=>n+s.pages.length,0)+pi;
      const button=document.createElement('button');button.className='nav-link';button.textContent=String(index+1).padStart(2,'0')+'  '+p[0];
      button.addEventListener('click',()=>render(index));button.dataset.index=index;group.appendChild(button);
    });
    nav.appendChild(group);
  });
}
function render(index){
  current=Math.max(0,Math.min(pages.length-1,index));
  const item=pages[current];
  pageEl.innerHTML='';
  const eyebrow=document.createElement('div');eyebrow.className='eyebrow';eyebrow.textContent='Раздел '+String(item.sectionIndex+1).padStart(2,'0')+' / '+item.section;pageEl.appendChild(eyebrow);
  const title=document.createElement('h1');title.textContent=item.title;pageEl.appendChild(title);
  item.paragraphs.forEach((paragraph,i)=>{
    const p=document.createElement('p');p.className=i===0?'lead':'';p.textContent=paragraph;pageEl.appendChild(p);
  });
  const rule=document.createElement('div');rule.className='rule';pageEl.appendChild(rule);
  const meta=document.createElement('div');meta.className='eyebrow';meta.textContent='CHESS FIELD GUIDE  ·  '+String(current+1).padStart(2,'0');pageEl.appendChild(meta);
  pageCount.textContent=String(current+1).padStart(2,'0')+' / '+String(pages.length).padStart(2,'0');
  sectionName.textContent=item.section;
  progress.st
