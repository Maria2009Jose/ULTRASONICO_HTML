# ULTRASONICO_HTML
<div style="text-align:center; font-family: Arial; padding:20px;">
  <h2>📡 Sensor Ultrasónico</h2>
  
  <div id="box" style="
      margin:auto;
      margin-top:20px;
      width:200px;
      height:200px;
      border-radius:20px;
      display:flex;
      align-items:center;
      justify-content:center;
      font-size:40px;
      font-weight:bold;
      color:white;
      background-color:gray;
      transition:0.5s;">
      
      <span id="value">-- cm</span>
  </div>
</div>

<script>
scope.onValue(function(data){

    var distance = parseFloat(data);
    var box = document.getElementById("box");
    var value = document.getElementById("value");

    value.innerHTML = distance + " cm";

    if(distance <= 10){
        box.style.backgroundColor = "#e74c3c"; // ROJO
    }
    else if(distance > 10 && distance <= 30){
        box.style.backgroundColor = "#f1c40f"; // AMARILLO
    }
    else{
        box.style.backgroundColor = "#2ecc71"; // VERDE
    }

});
</script>
