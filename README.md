<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Smart Traffic Management Simulator</title>
<link rel="stylesheet" href="styles.css" />
</head>
<body>

<div class="container">
  <h1>Smart Traffic Management Simulator</h1>

  <div class="control-group">
    <label for="vehicleSignal">Vehicle Number (Signal Violation): </label>
    <input type="text" id="vehicleSignal" placeholder="AP01AB1234" />
    <button onclick="detectSignalViolation()">Detect Violation</button>
  </div>

  <div class="control-group">
    <label for="trafficDensity">Traffic Density (0-100): </label>
    <input type="number" id="trafficDensity" min="0" max="100" value="30" />
    <button onclick="autoSignalControl()">Auto Signal Control</button>
  </div>

  <div class="control-group">
    <label for="roadWidth">Road Width (meters): </label>
    <input type="number" id="roadWidth" min="1" max="10" value="4" />
    <button onclick="manageOneWay()">Manage One-Way</button>
  </div>

  <div class="control-group">
    <label for="vehicleNoParking">Vehicle Number (No Parking): </label>
    <input type="text" id="vehicleNoParking" placeholder="TS09XY4567" />
    <label for="parkedTime">Parked Time (minutes): </label>
    <input type="number" id="parkedTime" min="0" max="100" value="5" />
    <button onclick="detectNoParking()">Detect No-Parking</button>
  </div>

  <div class="control-group">
    <label for="slotNumber">Parking Slot Number (1-5): </label>
    <input type="number" id="slotNumber" min="1" max="5" value="1" />
    <label for="slotStatus">Status: </label>
    <select id="slotStatus">
      <option value="true">Taken</option>
      <option value="false" selected>Empty</option>
    </select>
    <button onclick="updateParking()">Update Parking Slot</button>
    <button onclick="checkParking()">Check Parking Slots</button>
  </div>

  <div class="control-group">
    <label for="trafficJam">Traffic Jam Ahead: </label>
    <select id="trafficJam">
      <option value="true">Yes</option>
      <option value="false" selected>No</option>
    </select>
    <button onclick="routeInfo()">Route Info</button>
  </div>

  <div id="output"></div>
</div>

<script>
  let parkingSlots = [false, false, false, false, false];

  function appendOutput(text) {
    const output = document.getElementById('output');
    output.textContent += text + '\\n';
    output.scrollTop = output.scrollHeight;
  }

  function clearOutput() {
    document.getElementById('output').textContent = '';
  }

  function detectSignalViolation() {
    clearOutput();
    const vehicle = document.getElementById('vehicleSignal').value.trim();
    if (!vehicle) {
      appendOutput('Please enter vehicle number for signal violation.');
      return;
    }
    appendOutput(\`Vehicle \${vehicle} did not follow the signal!\`);
    appendOutput(\`Alert sent to traffic system and owner of \${vehicle}.\\n\`);
  }

  function autoSignalControl() {
    clearOutput();
    const density = parseInt(document.getElementById('trafficDensity').value);
    if (isNaN(density) || density < 0 || density > 100) {
      appendOutput('Enter valid traffic density between 0 and 100.');
      return;
    }
    if (density > 50) {
      appendOutput('Traffic is heavy. Signals adjusted automatically.\\n');
    } else {
      appendOutput('Normal traffic. Signals working as usual.\\n');
    }
  }

  function manageOneWay() {
    clearOutput();
    const width = parseFloat(document.getElementById('roadWidth').value);
    if (isNaN(width) || width <= 0) {
      appendOutput('Enter a valid road width.');
      return;
    }
    if (width < 5) {
      appendOutput('Road is narrow. One-way traffic enabled.\\n');
    } else {
      appendOutput('Two-way traffic allowed.\\n');
    }
  }

  function detectNoParking() {
    clearOutput();
    const vehicle = document.getElementById('vehicleNoParking').value.trim();
    const time = parseInt(document.getElementById('parkedTime').value);
    if (!vehicle) {
      appendOutput('Please enter vehicle number for no-parking detection.');
      return;
    }
    if (isNaN(time) || time < 0) {
      appendOutput('Enter valid parked time.');
      return;
    }
    if (time > 10) {
      appendOutput(\`Vehicle \${vehicle} parked too long in No-Parking zone.\`);
      appendOutput('Message sent to traffic management for action.\\n');
    } else {
      appendOutput(\`Vehicle \${vehicle} parking time acceptable.\\n\`);
    }
  }

  function updateParking() {
    clearOutput();
    const slot = parseInt(document.getElementById('slotNumber').value);
    const status = document.getElementById('slotStatus').value === 'true';
    if (slot < 1 || slot > 5) {
      appendOutput('Select a valid parking slot number between 1 and 5.');
      return;
    }
    parkingSlots[slot - 1] = status;
    appendOutput(\`Parking slot \${slot} updated to \${status ? 'Taken' : 'Empty'}.\\n\`);
  }

  function checkParking() {
    clearOutput();
    parkingSlots.forEach((status, i) => {
      appendOutput(\`Parking Slot \${i + 1}: \${status ? 'Taken' : 'Empty'}\`);
    });
    appendOutput('');
  }

  function routeInfo() {
    clearOutput();
    const jam = document.getElementById('trafficJam').value === 'true';
    if (jam) {
      appendOutput('Traffic jam ahead. Use alternate route (shown on digital board).\\n');
    } else {
      appendOutput('Route is clear. Proceed normally.\\n');
    }
  }
</script>

</body>
</html>
