pyLoad has two configurations, core.xml is for the pyLoad Core, plugin.xml for all the plugins. These are located in module/config/.

### <a name="sections_of_config" id="sections_of_config">Sections of config</a>

<div class="level3">

A short description for every setting

<div class="table sectionedit1">

<table class="inline">

<tbody>

<tr class="row0">

<th class="col0">section</th>

<th class="col1">standard setting</th>

<th class="col2">description</th>

</tr>

<tr class="row1">

<th class="col0" colspan="3">[remote]</th>

</tr>

<tr class="row2">

<td class="col0">listenaddr</td>

<td class="col1">192.168.1.254</td>

<td class="col2">sets the IP the core will listen on for connections from a remote interface. 0.0.0.0 listens on all interfaces</td>

</tr>

<tr class="row3">

<td class="col0">port</td>

<td class="col1">7227</td>

<td class="col2">sets the port the core will listen on for remote interfaces</td>

</tr>

<tr class="row4">

<td class="col0">username</td>

<td class="col1">admin</td>

<td class="col2">sets the username a remote interface has to use to authenticate</td>

</tr>

<tr class="row5">

<td class="col0">password</td>

<td class="col1">pwhere</td>

<td class="col2">sets the password a remote interface has to use to authenticate</td>

</tr>

<tr class="row6">

<th class="col0" colspan="3">[ssl]</th>

</tr>

<tr class="row7">

<td class="col0">activated</td>

<td class="col1">False</td>

<td class="col2">enables/disables connections over <acronym title="Secure Sockets Layer">SSL</acronym> for <acronym title="Graphical User Interface">GUI</acronym> and CLI</td>

</tr>

<tr class="row8">

<td class="col0">cert</td>

<td class="col1">ssl.srt</td>

<td class="col2">Certificate file for <acronym title="Secure Sockets Layer">SSL</acronym></td>

</tr>

<tr class="row9">

<td class="col0">key</td>

<td class="col1">ssl.key</td>

<td class="col2">Private key for <acronym title="Secure Sockets Layer">SSL</acronym></td>

</tr>

<tr class="row10">

<th class="col0" colspan="3">[webinterface]</th>

</tr>

<tr class="row11">

<td class="col0">activated</td>

<td class="col1">True</td>

<td class="col2">enable/disable the webinterface. set False to disable</td>

</tr>

<tr class="row12">

<td class="col0">host</td>

<td class="col1">0.0.0.0</td>

<td class="col2">sets the IP the core will listen on for connections. 0.0.0.0 listens on all interfaces</td>

</tr>

<tr class="row13">

<td class="col0">port</td>

<td class="col1">8000</td>

<td class="col2">sets the port for the webinterface to listen on.</td>

</tr>

<tr class="row14">

<td class="col0">username</td>

<td class="col1">User</td>

<td class="col2">sets the username for the webinterface login</td>

</tr>

<tr class="row15">

<td class="col0">password</td>

<td class="col1">webpw</td>

<td class="col2">sets the password for the webinterface login</td>

</tr>

<tr class="row16">

<td class="col0">template</td>

<td class="col1">default</td>

<td class="col2">template of the webinterface. Located in module/web/templates</td>

</tr>

<tr class="row17">

<td class="col0">local</td>

<td class="col1">True</td>

<td class="col2">?</td>

</tr>

<tr class="row18">

<td class="col0">ssl</td>

<td class="col1">False</td>

<td class="col2">currently not supported</td>

</tr>

<tr class="row19">

<td class="col0">username</td>

<td class="col1">None</td>

<td class="col2">sets the username to use to authenticate in the webinterface</td>

</tr>

<tr class="row20">

<td class="col0">adress</td>

<td class="col1">None</td>

<td class="col2">currently not supported?</td>

</tr>

<tr class="row21">

<td class="col0">extport</td>

<td class="col1">None</td>

<td class="col2">currently not supported?</td>

</tr>

<tr class="row22">

<td class="col0">pw</td>

<td class="col1">None</td>

<td class="col2">sets the password to use to authenticate in the webinterface</td>

</tr>

<tr class="row23">

<th class="col0" colspan="3">[log]</th>

</tr>

<tr class="row24">

<td class="col0">file_log</td>

<td class="col1">True</td>

<td class="col2">enables/disables logging</td>

</tr>

<tr class="row25">

<td class="col0">log_folder</td>

<td class="col1">Logs</td>

<td class="col2">directory the logs are stored</td>

</tr>

<tr class="row26">

<td class="col0">log_count</td>

<td class="col1">5</td>

<td class="col2">maximum number of files used for logging</td>

</tr>

<tr class="row27">

<th class="col0" colspan="3">[general]</th>

</tr>

<tr class="row28">

<td class="col0">language</td>

<td class="col1">de</td>

<td class="col2">sets the language. de (german) or en (english) or fr (french)</td>

</tr>

<tr class="row29">

<td class="col0">download_folder</td>

<td class="col1">downloads</td>

<td class="col2">folder where downloaded files will be saved</td>

</tr>

<tr class="row30">

<td class="col0">max_downloads</td>

<td class="col1">3</td>

<td class="col2">sets the maximum number of parallel downloads</td>

</tr>

<tr class="row31">

<td class="col0">link_file</td>

<td class="col1">links.txt</td>

<td class="col2">file with new links. one link per line</td>

</tr>

<tr class="row32">

<td class="col0">failed_file</td>

<td class="col1">failed_links.txt</td>

<td class="col2">links that failed to download will be backuped in this file</td>

</tr>

<tr class="row33">

<td class="col0">debug_mode</td>

<td class="col1">False</td>

<td class="col2">enables/disables debugging. useful if a plugin stops working.</td>

</tr>

<tr class="row34">

<td class="col0">max_download_time</td>

<td class="col1">5</td>

<td class="col2">time in hours after which a download will be timed out</td>

</tr>

<tr class="row35">

<td class="col0">checksum</td>

<td class="col1">True</td>

<td class="col2">?</td>

</tr>

<tr class="row36">

<th class="col0" colspan="3">[reconnect]</th>

</tr>

<tr class="row37">

<td class="col0">activated</td>

<td class="col1">False</td>

<td class="col2">enables/disables the use of reconnect</td>

</tr>

<tr class="row38">

<td class="col0">method</td>

<td class="col1">None</td>

<td class="col2">script runs on reconnect, e.g. ./reconnect.sh or reconnect.bat</td>

</tr>

<tr class="row39">

<td class="col0">startTime</td>

<td class="col1">0:00</td>

<td class="col2" rowspan="2">Time of day from when to when to enable reconnects</td>

</tr>

<tr class="row40">

<td class="col0">endTime</td>

<td class="col1">0:00</td>

</tr>

<tr class="row41">

<th class="col0" colspan="3">downloadTime</th>

</tr>

<tr class="row42">

<td class="col0">start</td>

<td class="col1">0:00</td>

<td class="col2" rowspan="2">Time of day from when to when to enable downloading</td>

</tr>

<tr class="row43">

<td class="col0">end</td>

<td class="col1">0:00</td>

</tr>

<tr class="row44">

<th class="col0" colspan="3">proxy</th>

</tr>

<tr class="row45">

<td class="col0">activated</td>

<td class="col1">False</td>

<td class="col2">enable/disable proxy</td>

</tr>

<tr class="row46">

<td class="col0">adress</td>

<td class="col1">[http://localhost:8080](/web/20151016043716/http://localhost:8080/ "http://localhost:8080")</td>

<td class="col2">Proxy address</td>

</tr>

<tr class="row47">

<td class="col0">protocol</td>

<td class="col1">http</td>

<td class="col2">Proxy protocol</td>

</tr>

</tbody>

</table>

</div>

</div>