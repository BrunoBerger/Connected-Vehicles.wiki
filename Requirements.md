These are the requirements I set myself for this project.

<table>
  <tr>
    <th>Context</th>
    <th>ID</th>
    <th>Requirement Description</th>
  </tr>
  <tr>
    <td rowspan="3">Data</td>
    <td>D1</td>
    <td>The software will monitor each manualy driven car</td>
  </tr>
  <tr>
    <td>D2</td>
    <td>The impact-sensors of the car will be monitored</td>
  </tr>
  <tr>
    <td>D3</td>
    <td>The drivers heartrate will be constantly checked</td>
  </tr>
  <tr>
    <td rowspan="6">General</td>
    <td>G1</td>
    <td>The Smart City will be simulated in real time, using <a href="https://carla.org/" target="_blank" rel="noopener noreferrer">CARLA</a></td>
  </tr>
  <tr>
    <td>G2</td>
    <td>Each car will communicate directly to the broker via MQTT</td>
  </tr>
  <tr>
    <td>G2.1</td>
    <td>Different Messages are send, based on the data</td>
  </tr>
  <tr>
    <td>G2.2</td>
    <td>A detected crash will send a message to the police-topic</td>
  </tr>
  <tr>
    <td>G2.3</td>
    <td>If the drivers vitals are critical, a message will be send to the ambulance-topic</td>
  </tr>
  <tr>
    <td>G3</td>
    <td>A monitored car can be added to the CARLA-Simulation anytime while its running</td>
  </tr>
</table>