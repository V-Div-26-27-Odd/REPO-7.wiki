
<h1>ED2 – Functional Analysis and Concept Generation</h1>

<h2>1. Introduction</h2>

<p>ED2 focuses on identifying the functions required for the development of the Mechatronic Perpetual Calendar and exploring different methods, mechanisms and components to perform these functions.</p>

<p>This activity includes identifying functions from user and designer perspectives, preparing a morphological chart, developing alternative concept designs and creating a functional tree.</p>

<hr>

<h2>2. Activity 1 – Functions from User and Designer Perspectives</h2>

<p>This activity identifies the requirements of the user and translates them into technical functions that can be implemented by the designer.</p>

<p>The user-perspective functions describe what the user expects from the product, while the designer-perspective functions describe how the product will fulfil those expectations.</p>

<h3>Table 1: User and Designer Perspective Functions</h3>

<table>
<thead>
<tr>
<th>Sl. No.</th>
<th>Functions from User Perspective</th>
<th>Functions from Designer Perspective</th>
</tr>
</thead>
<tbody>
<tr><td>1</td><td>View day</td><td>Receive day</td></tr>
<tr><td>2</td><td>View date</td><td>Receive date</td></tr>
<tr><td>3</td><td>View month and year</td><td>Receive month and year</td></tr>
<tr><td>4</td><td>View time</td><td>Receive time</td></tr>
<tr><td>5</td><td>Set date and time</td><td>Receive date and time</td></tr>
<tr><td>6</td><td>Select a year</td><td>Receive year</td></tr>
<tr><td>7</td><td>Navigate the calendar</td><td>Move between dates, months and years</td></tr>
<tr><td>8</td><td>Provide mechanical mechanism</td><td>Produce physical movement</td></tr>
<tr><td>9</td><td>Receive automatic updates</td><td>Provide information about festivals</td></tr>
<tr><td>10</td><td>Interact with the device</td><td>Use simple buttons for control</td></tr>
<tr><td>11</td><td>Check battery status</td><td>Manage battery power</td></tr>
<tr><td>12</td><td>Receive alerts</td><td>Generate reminder or alarm notifications</td></tr>
<tr><td>13</td><td>View additional information</td><td>Display optional information such as temperature and weather</td></tr>
<tr><td>14</td><td>Use it without yearly replacement</td><td>Continue with the same calendar every year</td></tr>
<tr><td>15</td><td>Carry/use it conveniently</td><td>Operate the calendar as a portable device</td></tr>
</tbody>
</table>

<hr>

<h2>3. Activity 2 – Morphological Chart</h2>

<p>A morphological chart is used to identify different possible methods, mechanisms and components for performing the functions of the product. Multiple alternatives are considered for each function to develop different possible concepts.</p>

<p>The following functions and alternatives were considered in the morphological chart:</p>

<ul>
<li>Obtain date and time</li>
<li>Process date information</li>
<li>Control mechanical display</li>
<li>Power supply</li>
<li>Charging methods</li>
<li>Display day, month and year</li>
<li>User input</li>
<li>Enclosure</li>
</ul>

<h3>Table 2: Morphological Chart</h3>

<p><strong></strong> Ensure that all component photographs and their labels are visible.</p>

<p><em>
<img width="1404" height="1120" alt="image" src="https://github.com/user-attachments/assets/b71b474c-ccc6-4e40-b6de-8c8b18ba086f" />
</em></p>

<hr>

<h2>4. Activity 3 – Concept Design</h2>

<p>Four alternative concepts were developed by selecting different combinations of components and mechanisms from the morphological chart. Each concept represents a possible solution for the Mechatronic Perpetual Calendar.</p>

<h3>4.1 Concept Selection Table</h3>

<table>
<thead>
<tr>
<th>Sl. No.</th>
<th>Subsystem</th>
<th>Concept 1</th>
<th>Concept 2</th>
<th>Concept 3</th>
<th>Concept 4</th>
</tr>
</thead>
<tbody>
<tr><td>1</td><td>Obtain date and time</td><td>DS1307</td><td>DS3231</td><td>Software RTC</td><td>Cloud RTC</td></tr>
<tr><td>2</td><td>Process information</td><td>ESP32</td><td>Arduino Uno</td><td>Raspberry Pi Pico</td><td>Raspberry Pi</td></tr>
<tr><td>3</td><td>Mechanical control</td><td>Servo motor</td><td>Stepper motor</td><td>DC gear motor</td><td>Solenoid</td></tr>
<tr><td>4</td><td>Power supply</td><td>Li-ion battery</td><td>Lithium-ion battery</td><td>Power bank</td><td>USB supply</td></tr>
<tr><td>5</td><td>Charging methods</td><td>Micro USB</td><td>USB-C (TP4056)</td><td>Solar panel</td><td>External charger</td></tr>
<tr><td>6</td><td>Display</td><td>Date wheel</td><td>LCD</td><td>OLED</td><td>TFT</td></tr>
<tr><td>7</td><td>User input</td><td>Push buttons</td><td>Rotary encoder</td><td>Touch sensor</td><td>Joystick</td></tr>
</tbody>
</table>

<p><em>Note: The table above follows the concept combinations in the supplied worksheet. The enclosure alternatives are also included in the morphological chart.</em></p>

<h3>4.2 Concept 1</h3>
<p><strong>Selected components:</strong> DS1307, ESP32, servo motor, Li-ion battery, Micro USB charging, date wheel and push buttons.</p>
<p><em>
<img width="1066" height="768" alt="image" src="https://github.com/user-attachments/assets/d01b96cf-7111-4c41-ae45-502ce7f163d2" />
</em></p>

<h3>4.3 Concept 2</h3>
<p><strong>Selected components:</strong> DS3231, Arduino Uno, stepper motor, lithium-ion battery, USB-C charging with TP4056, LCD and rotary encoder.</p>
<p><em>
<img width="1074" height="754" alt="image" src="https://github.com/user-attachments/assets/9fe8d349-cbe0-481a-9576-2f921a8a481e" />
</em></p>

<h3>4.4 Concept 3</h3>
<p><strong>Selected components:</strong> Software RTC, Raspberry Pi Pico, DC gear motor, power bank, solar panel, OLED and touch sensor.</p>
<p><em>
<img width="1600" height="1200" alt="WhatsApp Image 2026-10-04 at 11 19 54 PM" src="https://github.com/user-attachments/assets/1810cbc4-cd9b-4d86-b1c0-60c0525fd5aa" />
</em></p>

<h3>4.5 Concept 4</h3>
<p><strong>Selected components:</strong> Cloud RTC, Raspberry Pi, solenoid actuator, USB supply, external charger, TFT display and joystick.</p>
<p><em>
<img width="1600" height="1200" alt="WhatsApp Image 2026-10-04 at 11 19 53 PM" src="https://github.com/user-attachments/assets/2cb919d3-819b-4cbb-a860-ed8bd3745605" />
</em></p>

<p><strong>Note:</strong> Each team member should contribute one unique concept design. The sketches should clearly show the physical arrangement and working mechanism.</p>

<hr>

<h2>5. Activity 4 – Functional Tree</h2>

<p>A functional tree represents the main function of the product and divides it into smaller functions and sub-functions. It provides a structured representation of the operations required for the Mechatronic Perpetual Calendar.</p>

<h3>5.1 Main Function</h3>

<p><strong>To automatically display the correct date using a mechatronic system.</strong></p>

<h3>5.2 Functional Tree Diagram</h3>

<p>The functional tree includes the following major functions:</p>

<ul>
<li><strong>Acquire date and time:</strong> Obtain the current date and time and maintain accurate time.</li>
<li><strong>Process calendar information:</strong> Calculate the weekday, identify leap years and determine the number of days in each month.</li>
<li><strong>Control mechanical display:</strong> Determine the required wheel position, rotate the date wheel and establish its reference position.</li>
<li><strong>Display calendar information:</strong> Show the physical date and electronically display the day, month, year and time.</li>
<li><strong>Accept user input:</strong> Allow users to adjust settings and navigate the calendar.</li>
<li><strong>Manage power:</strong> Supply and regulate power and support battery charging.</li>
</ul>

<p><strong>Insert the digitally created functional tree diagram below.</strong></p>

<p><em>
<img width="832" height="437" alt="Screenshot 2026-10-04 222431" src="https://github.com/user-attachments/assets/c510fa30-2f50-45c9-9591-ccacbe2178f3" />
</em></p>

<hr>

<h2>6. Conclusion</h2>

<p>ED2 helped identify the user requirements and translate them into technical functions. The morphological chart provided alternative components and mechanisms, while the four concept designs explored different possible solutions. The functional tree organised the major functions and sub-functions of the proposed Mechatronic Perpetual Calendar, providing a foundation for further subsystem development.</p>
