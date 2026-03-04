<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Assis_Barber</title>
<style>
body{
    font-family: Arial, sans-serif;
    background:#111;
    color:white;
    text-align:center;
    margin:0;
}
header{
    background:#000;
    padding:20px;
    font-size:28px;
    font-weight:bold;
}
.container{
    padding:20px;
}
select,input,button{
    padding:10px;
    margin:10px;
    width:90%;
    max-width:300px;
    border:none;
    border-radius:5px;
}
button{
    background:#444;
    color:white;
    font-weight:bold;
    cursor:pointer;
}
button:hover{
    background:#777;
}
.footer{
    margin-top:30px;
    padding:15px;
    background:#000;
    font-size:14px;
}
</style>
</head>
<body>

<header>Assis_Barber</header>

<div class="container">

<h2>Agende seu horário</h2>

<select id="servico">
<option value="">Escolha o serviço</option>
<option value="Cabelo + Barba - $25">Cabelo + Barba - $25</option>
<option value="Cabelo - $20">Cabelo - $20</option>
<option value="Barba - $15">Barba - $15</option>
<option value="Pezinho - $10">Pezinho - $10</option>
<option value="Sobrancelha - $10">Sobrancelha - $10</option>
</select>

<input type="date" id="data">

<select id="horario">
<option value="">Escolha o horário</option>
</select>

<button onclick="agendar()">Confirmar Agendamento</button>

</div>

<div class="footer">
Feira de Santana - Bairro Registro<br>
Seg a Sex: 19h às 21h | Sábado: 08h às 18h<br>
Pagamento no local
</div>

<script>
const horarioSelect = document.getElementById("horario");
const dataInput = document.getElementById("data");

dataInput.addEventListener("change", function(){
    horarioSelect.innerHTML = '<option value="">Escolha o horário</option>';
    const dia = new Date(this.value).getDay();

    if(dia === 0){
        alert("Domingo fechado!");
        return;
    }

    let horarios = [];

    if(dia >=1 && dia <=5){
        horarios = ["19:00","20:00"];
    }

    if(dia === 6){
        horarios = ["08:00","09:00","10:00","11:00","12:00","13:00","14:00","15:00","16:00","17:00"];
    }

    horarios.forEach(h=>{
        const option = document.createElement("option");
        option.value = h;
        option.text = h;
        horarioSelect.appendChild(option);
    });
});

function agendar(){
    const servico = document.getElementById("servico").value;
    const data = document.getElementById("data").value;
    const horario = document.getElementById("horario").value;

    if(!servico || !data || !horario){
        alert("Preencha todos os campos!");
        return;
    }

    const mensagem = `Olá Assis! Quero confirmar meu horário:%0A Serviço: ${servico}%0A Data: ${data}%0A Horário: ${horario}`;
    const telefone = "5575981784877";

    window.open(`https://wa.me/${telefone}?text=${mensagem}`, "_blank");
}
</script>

</body>
</html>
