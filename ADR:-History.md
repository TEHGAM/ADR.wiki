<p>
This document summarizes information available from the <a href="https://github.com/TEHGAM/ADR/commits/master">commit log</a> of master branch in a more concise and easier to read form.
</p>
<table>
  <thead>
    <tr>
      <th width="75%" align="left">&nbsp;&nbsp;&nbsp;What's new</th>
      <th width="25%" align="right">Release&nbsp;info&nbsp;&nbsp;&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <ul>
          <li>
Updated Virtual Ammobox System to the latest development version, which also fixes the darkened appearance of item icons (<a href="https://github.com/TEHGAM/ADR/issues/358">#358</a>).
          </li>
          <li>
The list of possible weather conditions now includes rain and lightning.
          </li>
          <li>
Resolved the issue with players respawning stuck inside benches at home base (<a href="https://github.com/TEHGAM/ADR/issues/349">#349</a>).
          </li>
          <li>
Removed the duplicate elements of action menu (<a href="https://github.com/TEHGAM/ADR/issues/353">#353</a>).
          </li>
          <li>
Added a new transport depot model used for rearmament of vehicles from <a href="https://github.com/BJStevenson">BJStevenson</a> (<a href="https://github.com/TEHGAM/ADR/issues/356">#356</a>).
          </li>
          <li>
Fixed the problem with UAV terminal disappearing from players' inventory upon being revived by medic (<a href="https://github.com/TEHGAM/ADR/issues/351">#351</a>).
          </li>
          <li>
Improved the Bobcat crater removal script (<a href="https://github.com/TEHGAM/ADR/issues/343">#343</a>).
          </li>
        </ul>
      </td>
      <td align="right" valign="top">
        <dl>
          <dd><sup>Current&nbsp;version</sup><br><kbd>v3.4.5</kbd></dd>
          <dd><sup>Updated&nbsp;on</sup><br><tt>03.20.2015</tt></dd>
          <dd><sup>Shipping&nbsp;leader</sup><br><a href="https://github.com/tym32167">tym32167</a></dd>
          <dd><sup>Chnagelog&nbsp;by</sup><br><a href="https://github.com/Tourorist">Tourorist</a></dd>
        </dl>
      </td>
    </tr>
  </tbody>
</table>
<h3>Version history</h3>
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
      <td><kbd>v3.4.4</kbd></td>
      <td>
        <ul>
          <li>
Resolved a conflict with the inventory saving function (<a href="https://github.com/TEHGAM/ADR/issues/293">#293</a>).
          </li>
          <li>
Introduced a restriction on the use of Zeus camps.
          </li>
          <li>
Sling loading is now performed by the <a href="http://www.armaholic.com/page.php?id=19751">Bob_Gneus's script</a>.
          </li>
          <li>
Changed the spawn location of side mission rewards (<a href="https://github.com/TEHGAM/ADR/issues/334">#334</a>).
          </li>
          <li>
Added quad bikes to the nearby port; placed aircraft repair pads on the airfields of Feres, Therisa and the runway of lake Almyra.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.4.3</kbd></td>
      <td>
        <ul>
          <li>
Medics are now awarded <kbd>2</kbd> points for reviving fallen teammates (<a href="https://github.com/TEHGAM/ADR/issues/288">#288</a>).
          </li>
          <li>
During AO defense, among helicopters at their disposal the enemy forces now have only two Kajmans.
          </li>
          <li>
Sagonisi Outpost is now among the possible locations for side mission occurence.
          </li>
          <li>
Updated the view distance script (<a href="http://www.armaholic.com/page.php?id=19751">TAW_VD</a>) to <kbd>v1.4</kbd>, garbage collection script to <kbd>v1.9</kbd> (<a href="https://github.com/TEHGAM/ADR/issues/290">#290</a>).
          </li>
          <li>
Our branch of <a href="https://bitbucket.org/ahoyworld/aw-i-a-2">Invade &amp; Annex</a> now has a proper name — Annex Done Right (<a href="https://github.com/TEHGAM/ADR/issues/310">#310</a>).
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.4.2</kbd></td>
      <td>
        <ul>
          <li>
Repositioned the HEMTT trucks in such a way, to avoid them colliding with one another and exploding upon respawn (<a href="https://github.com/TEHGAM/ADR/issues/323">#323</a>).
          </li>
          <li>
Added the menu for <a href="http://www.armaholic.com/page.php?id=27757">controlling turret safety</a>, which allows helicopter pilots to restrict the use mounted MGs (<a href="https://github.com/TEHGAM/ADR/issues/322">#322</a>).
          </li>
          <li>
Updated the embedded TeamSpeak address.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.4.1</kbd></td>
      <td>
        <ul>
          <li>
Resolved a critical bug related to mirroring of passenger names in vehicles (<a href="https://github.com/TEHGAM/ADR/issues/303">#303</a>).
          </li>
          <li>
Widened the safe zone around base, to include the area of nearby aircraft hangars (<a href="https://github.com/TEHGAM/ADR/issues/2">#2</a>).
          </li>
          <li>
Added a ground decal highlighting the vehicle repair spot behind the base terminal (<a href="https://github.com/TEHGAM/ADR/issues/307">#307</a>).
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.4</kbd></td>
      <td>
        <ul>
          <li>
Fixed the display of information about crew members and passengers in a vehicle — this, along with other changes in <kbd>v3.4</kbd> (mentioned below) were contributed by <a href="https://github.com/PR9INICHEK">PR9INICHEK</a>.
          </li>
          <li>
Introduced a restriction on the use of helicopter slings to load resupply crates.
          </li>
          <li>
Upgraded the Virtual Ammobox System (VAS) script to <kbd>v2.6</kbd>.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.3</kbd></td>
      <td>
        <ul>
          <li>
Added three new helicopters from the official DLC.
          </li>
          <li>
Moved the main resupply crates inside the terminal.
          </li>
          <li>
Enabled the <a href="http://www.rtdynamics.com/">RotorLib</a> library.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.2.1</kbd></td>
      <td>
        <ul>
          <li>
Simplified a number of mission texts with the goal of making them more compact and easier to consume while in the heat of a battle, as well as less distracting for players already familiar with their content.
          </li>
          <li>
Changed the title of "Launchers" side mission to a more intuitive "Air Defense System" (as suggested by Sky).
          </li>
          <li>
Corrected an error in message formatting of the respawn screen (spotted by <a href="http://www.tehgam.com/viewtopic.php?p=10783#p10783">Noart</a>).
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.2</kbd></td>
      <td>
        <ul>
          <li>
Integrated the <a href="http://www.armaholic.com/page.php?id=27039">Laser designation script</a> for vehicles (authored by <a href="https://github.com//ussrlongbow">longbow</a>).
          </li>
          <li>
Disabled the artillery computer on mortars.
          </li>
          <li>
Replaced the Hellcat available at base from an armed version to its transport counterpart.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.1.1</kbd></td>
      <td>
        <ul>
          <li>
Added an armed Hellcat near the current spawn area of Pawnee, at the location of aircraft hangars.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.1</kbd></td>
      <td>
        <ul>
          <li>
Modified the mission texts to account for spatial constraints of game interface.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.0.2</kbd></td>
      <td>
         <ul>
           <li>
Gave players the option to respawn back at base via the <kbd>Enter</kbd> key press, as an alternative to waiting for revive (incapacitated mode).
           </li>
         </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v3.0.1</kbd></td>
      <td>
         <ul>
           <li>
Added the common mission briefing.
           </li>
           <li>
Added new translation strings. The localization effort is still ongoing.
           </li>
         </ul>
      </td>
    </tr>
    <tr>
    <td><kbd>v3.0</kbd></td>
      <td>
         <ul>
           <li>
Translated majority of the original materials (game messages, descriptions, etc.) from English into Russian (performed by <a href="https://github.com/KaMeG">KaMeG</a> and <a href="https://github.com/Tourorist">Tourorist</a>).
           </li>
           <li>
Now when you severely wounded, the screen displays information about the time remaining to respawn back at base, as well as distance to the nearest friendly medic (if such exists within 500m radius).
           </li>
           <li>
Removed all auxiliary ATVs, previously introduced in <kbd>v1.8</kbd>.
           </li>
           <li>
Lifted restriction on the use of thermal imaging modes on Titan launchers, reverting the change from <kbd>v1.7.1</kbd>.
           </li>
           <li>
Allowed the use of mortars.
           </li>
           <li>
Removed all dependencies on third-party extensions, thus leaving only the optional <a href="http://www.armaholic.com/page.php?id=6231">CBA</a>, <a href="http://www.armaholic.com/page.php?id=22150">JSRS</a> and <a href="http://www.armaholic.com/page.php?id=20816">VTS</a> addons.
           </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v2.0.1</kbd></td>
      <td>
        <ul>
          <li>
Updated the player revival script to <kbd>v0.98</kbd>.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v2.0</kbd></td>
      <td>
        <ul>
          <li>
Changed most mission scripts in connection with the upgrade of base <a href="http://www.ahoyworld.co.uk/topic/726-aw-invade-annex-changelog-and-download/">Invade &amp; Annex</a> to <kbd>v2.77</kbd>:
            <ul>
              <li>
                <p>
From now on, completing a side mission will require you to come into direct contact with its primary objective. For example, to secure intelligence you will have to perform action on a corresponding physical object, usually represented by laptop or briefcase.
                </p>
                <p>
This change rules out the previously available practice of either going solo, or completing objectives by destroying them remotely from a safe distance (e.g. as a pilot of CAS aircraft), making such approaches impossible and in some cases even resulting in an outright mission failure.
                </p>
              </li>
              <li>
Optimized several background processes to reduce <a href="https://en.wikipedia.org/wiki/Lag">synchronization errors</a> and increase the overall stability of the mission.
              </li>
            </ul>
          </li>
          <li>
Added a number of <a href="http://en.wikipedia.org/wiki/Quick-and-dirty">quick-and-dirty</a> solutions from third-party developers. As the result, a FPS increase is expected for some players.
          </li>
          <li>
Added scripts regulating the <a href="https://en.wikipedia.org/wiki/Garbage_collection_(computer_science)">garbage collection</a>. Among other tasks performed by them, the removal of unnecessary objects off the grid is expected to substantially increase server performance.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v1.8</kbd></td>
      <td>
        <ul>
          <li>
Marked <kbd>19</kbd> remote locations of the map, where players can find auxiliary ATV quad bikes.
            <ul>
              <li>
Now, when players are lost or left behind at a location outside the base and without means of transportation—instead of placing a request for evacuation—they can reach the nearest marked location and drive away on their own. Additional quad bikes appear there once every <kbd>5</kbd> seconds.
              </li>
            </ul>
          </li>
          <li>
Added an extra resupply crate, just west off the base terminal, to make rearming vehicles with equipment and weapons more convenient.
          </li>
          <li>
Arsenal is no longer available through cargo <a href="http://en.wikipedia.org/wiki/Heavy_Expanded_Mobility_Tactical_Truck">HEMTT</a>.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v1.7.2</kbd></td>
      <td>
        <ul>
          <li>
By popular demand, returned the option to completely turn off grass rendering.
          </li>
          <li>
Increased the chance of radio tower being enclosed by minefield up to <kbd>90</kbd> percent.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v1.7.1</kbd></td>
      <td>
        <ul>
          <li>
Disabled <a href="https://en.wikipedia.org/wiki/Thermographic_camera">thermal sights</a> for small arms and light weapons. From now on, this mode is reserved for built-in scopes in vehicles and aircraft, and available to infantry only through <a href="http://en.wikipedia.org/wiki/Laser_designator">laser designator</a>.
          </li>
          <li>
Removed the in-game option to completely turn off grass rendering.
          </li>
          <li>
Resolved all known issues with the squad management script.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v1.7</kbd></td>
      <td>
        <ul>
          <li>
Added a semi-autonomous <a href="http://forums.bistudio.com/showthread.php?148959-BTC-TK-punishment-script">TK punishment</a> script, in support of the corresponding item of <a href="https://github.com/TEHGAM/ADR/wiki/RW:-Rules">server rules</a>.
            <ul>
              <li>
<kbd>2</kbd> penalties — initially, after getting punished on two separate occasions by team killed player(s), the perpetrator is formally warned and reminded of the prohibited nature of such actions.
              </li>
              <li>
<kbd>10</kbd> penalties — upon reaching this mark, the player is punished with a full lockout of controls—character, as well as game—where the only way to exit game is by ending its process through the task manager. This punishment persists for the entire duration of current session, all the way up to mission restart. In other words, receiving <kbd>10</kbd> penalties from fellow players is equal in effect to getting a temporary ban from administrator.
              </li>
            </ul>
          </li>
          <li>
Arsenal is now available at any time through the ammunition-carrying cargo truck (HEMTT).
          </li>
          <li>
Fixed one more bug related to the duplication of squad management menu.
          </li>
          <li>
Removed the spectator mode for some administrators—<a href="http://www.tehgam.com/memberlist.php?mode=viewprofile&u=159">Cleric</a>, <a href="http://www.tehgam.com/memberlist.php?mode=viewprofile&u=66">[K]STELS</a> and <a href="http://www.tehgam.com/memberlist.php?mode=viewprofile&u=2">mexan</a>—who had their GUID's protected.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v1.6.2</kbd></td>
      <td>
        <ul>
          <li>
Increased the number of opponents (<a href="https://en.wikipedia.org/wiki/Artificial_intelligence_(video_games)">AI</a>) in the ranks of AO defenders and as part of a counter-attacking force, populating the mission area during its capture and a subsequent defense.
          </li>
          <li>
Increased the probability of a minefield occurrence near the AO radio tower from <kbd>50</kbd> to <kbd>80</kbd> percent.
          </li>
          <li>
Squad management is no longer tied to a physical object and is now available everywhere from the mouse scroll menu.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v1.6.1</kbd></td>
      <td>
        <ul>
          <li>
Restricted the use of <a href="https://en.wikipedia.org/wiki/Unmanned_aerial_vehicle">UAV</a> terminal to Operator class.
          </li>
          <li>
Increased the Greyhawk's respawn height at its initial base location, from <kbd>0.5</kbd> to <kbd>0.8</kbd> meters across <kbd>Y</kbd> axis.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v1.6</kbd></td>
      <td>
        <ul>
          <li>
Added the <a href="https://community.bistudio.com/wiki/Arsenal">Virtual Arsenal</a> menu, available from resupply crates at the base.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v1.5.3</kbd></td>
      <td>
        <ul>
          <li>
A number of fixes from <a href="https://github.com/AlNazir">Al Nazir</a>.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v1.5.2</kbd></td>
      <td>
        <ul>
          <li>
Perimeter defense from the counter-attacking enemy is now prerequisite second step towards completion of active objective (AO) and ensues right after the main defending force at current location is eliminated.
          </li>
          <li>
The time allocated for AO defense has been increased to <kbd>15</kbd> minutes (+<kbd>1-10</kbd>, as a random number).
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>v1.5.1</kbd></td>
      <td>
        <ul>
          <li>
A number of fixes from <a href="https://github.com/vosur">vosur</a>.
          </li>
          <li>
Enabled the squad management menu, using which players can now switch squads while located near the base.
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><kbd>1.5</kbd></td>
      <td>
        <ul>
          <li>
Replaced the revival script with <a href="http://www.armaholic.com/page.php?id=18955">=BTC=_revive</a> by <a href="http://www.giallustio.altervista.org/">Giallustio</a>.
          </li>
          <li>
Added the <a href="https://github.com/TEHGAM/ADR/tree/master/Annex_Done_Right.Altis/scripts/DOM_squad">DOM_squad</a> script by Xeno, used for managing squads.
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
<blockquote>
The project uses semantic versioning (<a href="http://semver.org/">SemVer</a>) for numbering of public releases.
</blockquote>