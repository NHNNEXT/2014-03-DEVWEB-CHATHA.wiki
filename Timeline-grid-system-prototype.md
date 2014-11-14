# Timeline grid system prototype
```
<style>
    body{margin:0}
.table{position:absolute;top:0;left:0;width:100%;height:100%}
.schedule{width: 10%;position:absolute;background:red}
.mon{left:0;}
.tue{left:10%;}
.wed{left:20%;}
.s10-00{top:5%}
.s10-30{top:10%}
.s11-00{top:15%}
.s11-30{top:20%}
.s12-00{top:25%}
.s12-30{top:30%}
.e10-00{bottom:95%}
.e10-30{bottom:90%}
.e11-00{bottom:85%}
.e11-30{bottom:80%}
.e12-00{bottom:75%}
.e12-30{bottom:70%}
</style>
<div class="table">
    <div class="schedule mon s10-30 e12-30">일정</div>    
    <div class="schedule tue s10-00 e11-00">일정</div>
    <div class="schedule wed s11-00 e12-00">일정</div>
</div>
```