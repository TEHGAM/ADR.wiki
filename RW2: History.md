The document represents information available from the [tape change]
(https://github.com/TEHGAM/RW2/commits/master) in a concise and easier to read form.
<table>
  <thead>
    <tr>
      <th width="75%" align="left">&nbsp;&nbsp;&nbsp;Changes</th>
      <th width="25%" align="right">In&nbsp;the release&nbsp;&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <ul>
<li>Fixed critical bug associated with the duplication of names of passengers (#303).</li>
<li>Expanded security zone on the base (~ 800m) (#2).</li>
<li>Added marker for repair place (#307).</li>
        </ul>
   </td>
      <td align="right" valign="top">
        <dl>
          <dd>The current version<br>[<code>3.4.1</code>]</dd>
          <dd>Date&nbsp;updates<br>17 November 2014</dd>
          <dd>The author assembly<br><a href="/tym32167">tym32167</a></dd>
          <dd>Logging<br><a href="/Tourorist">Tourorist</a></dd>
        </dl>
      </td>
    </tr>
  </tbody>
</table>

<h3>Previous Editions</h3>
<p>Here you can find information on past releases. The list is sorted in reverse chronological order.</p>
<table>
  <thead>
    <tr>
      <th align="left">Version</th>
      <th align="left">&nbsp;&nbsp;&nbsp;Changes</th>
    </tr>
  </thead>
  <tbody>
<tr>
      <td>[<code>3.4</code>]</td>
      <td>
        <ul>
<li>Expanded safety zone of base (fixed <a href="/Noart537">Noart</a>).</li>
<li>The number of crew members and passengers now displays correctly (fixed <a href="/PR9INICHEK">PR9INICHEK</a>).</li>
<li>Added a ban on the capture hook boxes with weapons and equipment (fixed <a href="/PR9INICHEK">PR9INICHEK</a>).</li>
<li>Updated script gear and equipment (VAS) to [ ver.2.6 ] (fixed <a href="/PR9INICHEK">PR9INICHEK</a>).</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>[<code>3.3</code>]</td>
      <td>
        <ul>
<li>Added three helicopters from the new official DLC.</li>
<li>Moved boxes of weapons and equipment in the terminal.</li>
<li>Add Library <a href="http://www.rtdynamics.com/">RotorLib</a> in the server.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>[<code>3.2.1</code>]</td>
      <td>
        <ul>
<li>Simplification of text messages mission.</li>
<li>Renamed side mission "Puskoviki" more intuitive version of "air defense system" (an offer from Sky).</li>
<li>Corrected errors in formatting reports of revival an respawn (noticed <a href="http://www.tehgam.com/viewtopic.php?p=10783#p10783">Noart</a>).</li>
        </ul>
      </td>
    </tr>
<tr>
<td>[<code>3.2</code>]</td>
  <td>
     <ul>
<li>Added a script of the <a href="http://www.armaholic.com/page.php?id=27039">indication purposes</a> for military equipment (added <a href="/ussrlongbow">Longbow</a>).</li>
<li>Disabled mortar ballistic computer.</li>
<li>Replacement combat helicopter on the transport helicopter (Hellcat). <i>/alternative/ Replacing combat modifications to the transport modification.</i></li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>3.1.1</code>]</td>
  <td>
     <ul>
<li>Added combat helicopter Hellcat.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>3.1</code>]</td>
  <td>
     <ul>
<li>Simplified game messages because of a limitation of the interface.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>3.0.2</code>]</td>
  <td>
     <ul>
<li>Added the possibility of revival based on when you press the <kbd>Enter</kbd>, while waiting for medical care <i>(mode injured)</i>.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>3.0.1</code>]</td>
  <td>
     <ul>
<li>Added common instruction for mission</li>
<li>Added new translation. <i>Localization RU</i></li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>3.0</code>]</td>
  <td>
     <ul>
<li>Most of the text (game messages, descriptions, etc.) is translated from English into Russian (translated By <a href="/Tourorist">Tourorist</a> and <a href="/KaMeG">KaMeG</a>).</li>
<li>Now when You severely wounded, the screen displays information about the remaining time before regeneration and the distance to the nearest physician near you (~ 500m).</li>
<li>Removed the previously installed ATVs in [<code>ver.1.8</code>].</li>
<li>Allowed to use thermal imaging to launchers Titan. Previously, it was forbidden in [<code>ver.1.7.1</code>].</li>
<li>Allowed to use mortars.</li>
<li>Only supported <a href="http://www.armaholic.com/page.php?id=6231">CBA</a>, <a href="http://www.armaholic.com/page.php?id=22150">JSRS</a> and <a href="http://www.armaholic.com/page.php?id=20816">VTS</a> modifications.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>2.0.1</code>]</td>
  <td>
     <ul>
<li>Updated script Revival [<code>ver.0.98</code>].</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>2.0</code>]</td>
  <td>
     <ul>
<li>Many changes in the scripts in connection with the upgrade <a href="http://www.ahoyworld.co.uk/topic/726-aw-invade-annex-changelog-and-download/">Invade &amp; Annex</a> to the new version  [<code>ver.2.77</code>].
<ul><li>Now, most of side mission, their execution requires direct contact with the main object reference. For example, the capture of intelligence, by downloading information from the found laptop. <i>This makes it impossible the remote destruction of the object.</i></li>
<li>Optimization of background processes to reduce timing errors and increase the stability of the mission.</li></ul></li>
<li>Added a few "Dirty hacks" from third-party developers. Is expected to increase FPS of most the players (~ 25%).</li>
<li>Added scripts <a href="https://en.wikipedia.org/wiki/Garbage_collection_(computer_science)"><i>garbage collection (GC)</i></a>. Is expected to increase performance by removing unnecessary objects.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.8</code>]</td>
  <td>
     <ul>
<li>Added 19 quads and markers on the map <i>For self-evacuation</i>.</li>
<li>Added box weapons at auto-parking at the terminal.</li>
<li>Arsenal more is not available through cargo HEMTT.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.7.2</code>]</td>
  <td>
     <ul>
<li>By popular demand, returned the ability to completely turn off the grass.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.7.1</code>]</td>
  <td>
     <ul>
<li>The thermal imager is available only to technique and <a href="http://en.wikipedia.org/wiki/Laser_designator">laser designator</a>.</li>
<li>Added the ability to completely turn off the grass.</li>
<li>Fixed problem with squads menu.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.7</code>]</td>
  <td>
     <ul>
<li>Added script <a href="http://forums.bistudio.com/showthread.php?148959-BTC-TK-punishment-script">=BTC=_TK (Teamkill)</a> in support of the corresponding item <a href="https://github.com/TEHGAM/RW2/wiki/RW:-Rules">Rules RW</a>.
<ul><li>2 of punishment - a warning.</li><li>10 penalties - blocking control character (Valid to restart the mission).</li></ul></li>
<li>Arsenal is available through cargo HEMTT.</li>
<li>Fixed another bug with duplicate squad menu.</li>
<li>Removed mode observer for the administration.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.6.2</code>]</td>
  <td>
     <ul>
<li>Increased the number of opponents (AI) in the ranks of the  defenders of the main mission during its capture and defense.</li>
<li>Changed the probability occurrence of a minefield for the radio tower on the main mission from 50% to 90%.</li>
<li>Menu squad available everywhere.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.6.1</code>]</td>
  <td>
     <ul>
<li>Now the terminal UAV is available only to an operator UAV.</li>
<li>Increased height respawn for Greyhawk from 0.5m to 0.8m (Y-axis).</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.6</code>]</td>
  <td>
     <ul>
<li>Added Arsenal through<i>(in)</i> boxes with weapons and equipment.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.5.3</code>]</td>
  <td>
     <ul>
<li>A number of fixes from <a href="/AlNazir">Al Nazir</a>.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.5.2</code>]</td>
  <td>
     <ul>
<li>Added defense after capturing mission.</li>
<li>The time defense of the mission has been increased to 15 min (+random 1-10 min).</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.5.1</code>]</td>
  <td>
     <ul>
<li>A number of fixes from <a href="/vosur">vosur</a>.</li>
<li>Added menu group. Change the squad is possible only on the base.</li>
     </ul>
  </td>
</tr>
<tr>
<td>[<code>1.5</code>]</td>
  <td>
     <ul>
<li>Script revival replaced <a href="http://www.armaholic.com/page.php?id=18955">=BTC=_revive</a></li>
     </ul>
  </td>
</tr>