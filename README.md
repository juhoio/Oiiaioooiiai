# Oiiaioooiiai
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>학생 진로검사</title>

<style>
body{
    font-family: Arial, sans-serif;
    background:#f4f7fc;
    padding:20px;
}

.container{
    max-width:700px;
    margin:auto;
    background:white;
    padding:30px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
}

h1{
    text-align:center;
    color:#2c6e49;
}

.question{
    margin:20px 0;
}

button{
    background:#2c6e49;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:5px;
    cursor:pointer;
}

button:hover{
    background:#24563a;
}

#result{
    margin-top:30px;
    padding:20px;
    background:#eef7f1;
    border-radius:10px;
    display:none;
}
</style>
</head>

<body>

<div class="container">

<h1>🎯 학생 진로검사</h1>

<div class="question">
    <p>1. 사람들에게 설명하고 가르치는 것이 즐겁다.</p>
    <input type="radio" name="q1" value="teacher"> 예
    <input type="radio" name="q1" value="other"> 아니오
</div>

<div class="question">
    <p>2. 컴퓨터와 기술에 관심이 많다.</p>
    <input type="radio" name="q2" value="developer"> 예
    <input type="radio" name="q2" value="other"> 아니오
</div>

<div class="question">
    <p>3. 그림, 디자인, 창작 활동을 좋아한다.</p>
    <input type="radio" name="q3" value="designer"> 예
    <input type="radio" name="q3" value="other"> 아니오
</div>

<div class="question">
    <p>4. 사람의 마음을 이해하고 돕고 싶다.</p>
    <input type="radio" name="q4" value="counselor"> 예
    <input type="radio" name="q4" value="other"> 아니오
</div>

<div class="question">
    <p>5. 새로운 것을 연구하고 실험하는 것을 좋아한다.</p>
    <input type="radio" name="q5" value="researcher"> 예
    <input type="radio" name="q5" value="other"> 아니오
</div>

<button onclick="checkCareer()">결과 보기</button>

<div id="result"></div>

</div>

<script>
function checkCareer(){

    let scores = {
        teacher:0,
        developer:0,
        designer:0,
        counselor:0,
        researcher:0
    };

    for(let i=1;i<=5;i++){
        let selected =
            document.querySelector(`input[name="q${i}"]:checked`);

        if(selected && selected.value !== "other"){
            scores[selected.value]++;
        }
    }

    let bestCareer =
        Object.keys(scores).reduce((a,b)=>
        scores[a] > scores[b] ? a : b);

    let resultText = "";

    switch(bestCareer){

        case "teacher":
            resultText =
            "👨‍🏫 추천 진로: 교사<br>교육과 학생 지도에 적성이 있습니다.";
            break;

        case "developer":
            resultText =
            "💻 추천 진로: 소프트웨어 개발자<br>프로그래밍과 IT 분야에 적성이 있습니다.";
            break;

        case "designer":
            resultText =
            "🎨 추천 진로: 디자이너<br>창의성과 표현 능력이 강합니다.";
            break;

        case "counselor":
            resultText =
            "🧠 추천 진로: 상담사<br>공감 능력과 의사소통 능력이 뛰어납니다.";
            break;

        case "researcher":
            resultText =
            "🔬 추천 진로: 연구원<br>탐구심과 분석력이 강합니다.";
            break;
    }

    document.getElementById("result").style.display="block";
    document.getElementById("result").innerHTML=resultText;
}
</script>

</body>
</html>
