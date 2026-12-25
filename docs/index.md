## 欢迎光临寒舍

<section class="guisheng-feature" aria-labelledby="guisheng-feature-title">
<div class="guisheng-feature__eyebrow">归声项目组 · 活动纪实</div>
<h2 id="guisheng-feature-title">2026—2027 秋冬归声书信交流活动</h2>
<a class="guisheng-feature__preview" href="guisheng/" aria-label="查看归声书信交流活动纪实专栏">
<img src="guisheng/images/2026-2027-autumn-winter-letter-exchange-checkin-v2.jpg" alt="求是学院活动纪实签到表：浙江大学与青海省黄南州民族高级中学“归声”书信交流公益项目">
</a>
<p class="guisheng-feature__caption">纸质签到表原始照片</p>
<div class="guisheng-feature__actions">
<a class="guisheng-button" href="guisheng/images/2026-2027-autumn-winter-letter-exchange-checkin-v2.jpg" download="26-27秋冬归声书信交流活动活动记实纸质签到表.jpg">下载原图</a>
<a class="guisheng-button guisheng-button--secondary" href="guisheng/">进入活动专栏</a>
</div>
</section>

!!! info "公告"

    持续施工中👨‍💻……

---


<div class="quote-card">
    <div class="quote-mark">“</div>
    <a id="quote-link"><div id="quote-text">可以有不说出来的真话。但绝对不能讲假话。 </div></a>
    <div class="quote-author">——黄文俞</div>
</div>

<script>
const quotes = [
    {text:"可以有不说出来的真话。但绝对不能讲假话。",author:"黄文俞",link:"https://hhhhalcyon.github.io/article/2023/02/#_4"},
    {text:"那么如果有人说：“这是值得沉思的啊！”<br>那么我说：“你沉思过了没有？”<br>我仿佛又听到轮船的汽笛悠然长鸣……",author:"木心",link:"https://hhhhalcyon.github.io/article/2026/07/#_2"},
    {text:"请把全宇宙的声音设想成五彩缤纷的碎片，<br>试着像孩子一样坐在地上寻找并且适度地丢弃",author:"酒恩",link:"https://hhhhalcyon.github.io/article/2026/09"},
    {text:"中国政法大学法学院教授罗翔说，每当自己陷入职业的虚无与犬儒，<br>都会想起江平手书的那四个大字：法治天下。",author:"中国新闻网",link:"https://hhhhalcyon.github.io/article/2024/01"},
    {text:"每个作家必须正视这一新的现实，<br>超越语言的垃圾，恢复汉语的丰富、敏锐与新鲜，<br>重新为世界命名。",author:"北岛",link:"https://hhhhalcyon.github.io/article/2026/11"},
    {text:"大冰直播间里真正值得注视的<br>不是坐在屏幕前侃侃而谈的大冰，<br>而是深夜涌进他直播间的数万名沉默的人。",author:"《南方人物周刊》",link:"https://hhhhalcyon.github.io/article/2026/03"}
];

let index = 0;

setInterval(()=>{
    const box=document.getElementById("quote-text");
    const link=document.getElementById("quote-link");
    const author=document.querySelector(".quote-author");
    box.style.opacity=0;
    author.style.opacity=0;
    setTimeout(()=>{
        index=(index+1)%quotes.length;
        box.innerHTML=quotes[index].text;
        link.href=quotes[index].link;
        author.innerHTML="—— "+quotes[index].author;
        box.style.opacity=1;
        author.style.opacity=1;
    },600);
},4000);

</script>


## 最近更新

- [归声书信交流活动纪实：2026—2027 秋冬纸质签到表](guisheng/)
- [南洋寻踪：郁达夫之死](https://hhhhalcyon.github.io/article/2026/10)
- [再见《南方周末》｜1984年，他们要去创造一个时代](https://hhhhalcyon.github.io/article/2023/02)
- [「20代最重要的事之一是隔绝噪音。」](https://hhhhalcyon.github.io/article/2026/09)
- [在法兰西公学院的阳台上，望见不妥协的灵魂](article/2026/05.md)
- [北岛在2011年香港书展的演讲：古老的敌意](article/2026/11.md)
