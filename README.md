# Hydration-Buddy
Cute drinking water reminder app, with customized characters
<div style="text-align:center; margin-bottom:20px;">
  <img id="buddy" src="thirsty.png" style="width:200px; border-radius:20px;" />
  <div style="margin-top:10px;">
    <button onclick="drinkWater()">I Drank Water 💧</button>
    <button onclick="snooze()">Snooze 😢</button>
  </div>
</div>
script>
function drinkWater(){
  document.getElementById('buddy').src = 'happy.png';
  // also add +1 to glasses here later
}
function snooze(){
  document.getElementById('buddy').src = 'sad.png';
}
</script>
