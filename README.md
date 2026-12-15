<div align="center">

<h1>switchMAX</h1>

<p>
developed and maintained by
<a href="https://www.initmax.com"><img alt="initMAX" src="./.readme/logo/initmax-logo-framed.svg" height="22" valign="middle"></a>
and community
</p>

<p><strong>Find the switch port behind a network problem.</strong><br>
See link state, utilisation and active problems on a Zabbix dashboard. Open any port for its RX and TX rates and a traffic graph. In PRO, match the layout to your hardware and display sparklines on the ports.</p>

<p>
<img src="./.readme/badge/zabbix.svg" alt="Zabbix 6.0-8.0">
<img src="./.readme/badge/version.svg" alt="version 0.1.0">
<img src="./.readme/badge/php.svg" alt="PHP 7.4+">
<img src="./.readme/badge/free.svg" alt="FREE AGPLv3">
<img src="./.readme/badge/pro.svg" alt="PRO commercial">
<img src="./.readme/badge/gpg.svg" alt="GPG signed">
</p>

<p>
<a href="#what-you-can-build"><strong>Features</strong></a> &nbsp;·&nbsp;
<a href="#examples"><strong>Examples</strong></a> &nbsp;·&nbsp;
<a href="#install"><strong>Install</strong></a> &nbsp;·&nbsp;
<a href="#free-vs-pro"><strong>FREE vs PRO</strong></a> &nbsp;·&nbsp;
<a href="https://portal.initmax.com"><strong>Portal</strong></a> &nbsp;·&nbsp;
<a href="https://www.initmax.com/wiki/switchmax/"><strong>Docs</strong></a>
</p>

<br>

<img src="./.readme/screen/01-overview.png" width="880" alt="Switch panels in Zabbix with traffic history and port problems in switchMAX PRO">

</div>

---

## Why switchMAX

A camera stops responding. Open its switch on the dashboard, find the port by its label and check whether the link is down or traffic has stopped. **switchMAX** uses the interface items Zabbix already collects.

## What you can build

<table>
<tr>
<td width="50%" valign="top">

**Access switch overview**

See all discovered physical ports and uplinks. Check speed and load at a glance.

</td>
<td width="50%" valign="top">

**First response**

Open the affected port for its current receive and transmit rates and active problems.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Hardware layout** <sub>PRO</sub>

Choose a model or draw your own. Match the numbering and port groups to the device in the rack.

</td>
<td width="50%" valign="top">

**In-port charts** <sub>PRO</sub>

Show a small chart on each port and a larger one with errors and discards in the popup.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**PoE monitoring** <sub>PRO</sub>

Use an existing power item to light a custom LED on the port feeding an access point.

</td>
<td width="50%" valign="top">

**Linked dashboards** <sub>PRO</sub>

Select a port to update an Item value or Graph (classic) widget on Zabbix 7.0+.

</td>
</tr>
</table>

## Examples

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/02-faceplate.png" alt="Classic panel with labelled ports and uplinks"><br><small><b>Classic (FREE and PRO)</b> - see which links are up and where the uplinks are</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/03-catalyst.png" alt="Cisco Catalyst layout with a chart per port"><br><small><b>Hardware panel (PRO)</b> - follow the physical port order and spot busy links</small></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/04-port-panel.png" alt="Port detail with RX and TX traffic history"><br><small><b>Port details (PRO)</b> - compare traffic in both directions and check error counters</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/05-designer.png" alt="Panel designer with a preview of the ports"><br><small><b>Panel designer (PRO)</b> - arrange ports and indicators, preview traffic and export JSON</small></td>
</tr>
</table>

<details>
<summary>Inspect a healthy port and a port with errors on the same dashboard (PRO)</summary>

Click port 7 on the Cisco switch to check the gate camera's link speed and three hours of RX and TX traffic.

<img src="./.readme/screen/13-dashboard-healthy.png" width="880" alt="Cisco, Ubiquiti and MikroTik switches on a Zabbix dashboard with the traffic graph for port 7 open.">

Port 9 is up, but Zabbix reports a high error rate. Click the problem below the graph to investigate.

<img src="./.readme/screen/14-dashboard-alert.png" width="880" alt="The same dashboard with a high error rate warning and inbound errors on port 9.">

</details>

<details>
<summary>Check all problems on one switch (PRO)</summary>

Hover over the problem count on the Cisco panel. The switch has two failed links, a high error rate on port 9 and high CPU usage. The three ports disabled by the administrator have no active alerts, so the count stays at four.

<img src="./.readme/screen/15-device-summary.png" width="880" alt="The Cisco display shows four active problems. The UniFi and MikroTik switches are healthy.">

Click the count to open **Monitoring → Problems** filtered to this switch. Check the severity and duration of each problem.

</details>

<details>
<summary>All 19 hardware panels (PRO)</summary>

<img src="./.readme/screen/07-models-cisco.png" width="880" alt="The C9200L reports four problems. Compare its display and uplink positions with the healthy C9300L, 2960 and 2960X.">

<img src="./.readme/screen/08-models-unifi.png" width="880" alt="The USW-16-POE reports a failed link on port 12 and high CPU usage. Both larger UniFi switches are healthy.">

<img src="./.readme/screen/09-models-aruba-fortinet.png" width="880" alt="The two Aruba switches are healthy. The FortiSwitch reports a high error rate on port 8 even though its link is up.">

<img src="./.readme/screen/10-models-mikrotik-dell.png" width="880" alt="Compare the uplink groups on the MikroTik CRS326 and CRS354 with the Dell N1548 stack indicator and ports.">

<img src="./.readme/screen/11-models-tplink-dlink.png" width="880" alt="Compare the JetStream indicator matrix, the Omada port layout and the paired copper and fibre ports on the D-Link.">

<img src="./.readme/screen/12-models-compact.png" width="880" alt="The Juniper EX2300-C reports two failed links and a high error rate on port 10. Both NETGEAR switches are healthy.">

</details>

## Configuration

Select **Host**. The standard mapping uses `component: network` to discover items, `interface` to group them by port and the optional `description` tag for labels. **Port shows** controls the label, speed and lights. Open **Layout and Appearance** to set the port order and ports per row. FREE shows the same sections as PRO. Expand a section such as **Port popup** to explore the locked options and their help. Only the enabled controls affect the widget.

In FREE, open a port to see the last hour of traffic. The chart shows TX above zero and RX below, with the current rates underneath. It reads history only for the port you open. PRO adds the **Traffic sparkline** checkbox under **Port shows** and lets you change the chart style, scale and time period.

### PRO settings

Under **Layout and Appearance**, select one of 19 panels across 10 vendors or use **Design panel**. Start from a model or layout, bind ports by number and medium or exact interface name, and choose their behaviour. Test the layout with sample data, then apply the widget to check the live interfaces. **Import JSON** and **Edit JSON** open a draft. **Download JSON** saves a copy in your browser. Check interface names before sharing a file.

A Super admin can choose **Save as new panel** or **Update shared panel**. Zabbix stores shared panels and presets in its database, so every frontend using that database can load them. Save the dashboard to keep the panel selected for this widget.

Use **Searched interfaces** for different tags and uplink rules. **Displayed problems** controls severity, placement and device problems. A custom LED needs a matching monitored item. The widget does not configure the switch.

On Zabbix 7.0 and later, **Port popup → Interaction** controls what happens when you select a port. **Popup and broadcast** keeps the default behaviour. **Broadcast only** sends the port's item IDs and the host ID to connected widgets without opening a popup, even on hover. **Popup only** opens the port details without sending the selection. Switching modes preserves the configured popup rows.

Choose the **Port graph** in **Layout and Appearance** and the **Popup graph** in **Port popup** separately. Both offer mirrored areas, mirrored lines, mirrored bars, lines and a staircase. For example, use mirrored areas to see the traffic direction on small ports and lines to compare RX and TX in the popup. **None** hides the popup graph and keeps the current rates.

When broadcasting on Zabbix 7.0 or later, choose what connected widgets receive in **Port popup**.

- **Broadcast item** controls a single item, for example in **Item value**. Automatic picks operational status, then RX, then the first available item. An explicit choice clears the value if that metric is missing on the selected port.
- **Broadcast item list** sends all discovered items or a pair of counters for traffic, errors or discarded packets.
- To compare both directions below the switch, add a **Graph (classic)** widget, choose **Graph** as the source and select switchMAX as the widget supplying the graph. The graph selection is independent of both item settings. Each port needs an existing normal or stacked Zabbix graph with its RX and TX items. A graph prototype works too. switchMAX prefers the graph with the fewest additional items on the same interface, then the lowest graph ID. The saved graph defines the colours and drawing style. switchMAX leaves the host configuration unchanged.

**Presets** save time when adding switches. Compact, Standard and Detail ship with the widget, and a Super admin can save the current form as a preset that every switchMAX on the frontend then offers.

<div align="center">
<img src="./.readme/screen/06-settings.png" width="440" alt="switchMAX PRO settings in Zabbix">
</div>

## Install

Both editions use GPG-signed `deb` and `rpm` packages from the [initMAX repository](https://repo.initmax.com/) with `apt`, `dnf` or `zypper`. For a Zabbix frontend in Docker, the same repository provides an Alpine `apk` package. The Docker tab of the Portal installer generates the Dockerfile block.

### Easiest way - the guided installer on the Portal

Select your edition and operating system. Sign in for your PRO repository token. After installation, check **Administration → General → Modules** on each frontend.

<p align="center"><a href="https://portal.initmax.com/catalog/zabbix-switchmax#how-to-install"><strong>→ Open the installer on the Portal</strong></a></p>

For a manual installation, use the [FREE source ZIP](https://repo.initmax.com/zabbix/free/zip/switchmax/) or sign in to the [Portal](https://portal.initmax.com/) for the PRO archive.

### Upgrading a manual installation

Back up the module directory and the Zabbix database first. Keep the existing module registered. Install the package on each frontend and check the deployment output. Verify that only one switchMAX module is listed, that its enabled state is unchanged and that your saved dashboards still open.

If the installer reports `DEFERRED`, the file installation alone does not confirm migration. Check that the deployment helper can read the frontend database configuration and use the database client. On a package-based frontend, run `sudo /usr/libexec/initmax-widget-deploy-switchmax` again, then repeat the checks. For container deployments, follow the Docker instructions on the Portal and check the environment available to the deployment process.

## FREE vs PRO

FREE covers current port status and traffic without a licence limit on the number of ports. Choose PRO for hardware layouts, in-port sparklines, configurable charts, diagnostics and connected widgets.

| Feature | FREE | PRO |
| ------------------------------------------------------------------------------------- | :----: | :----: |
| Automatic port discovery from standard interface tags | ✅ | ✅ |
| Classic panel with all discovered physical ports, including uplinks | ✅ | ✅ |
| Port labels, link speed, link and load LEDs | ✅ | ✅ |
| Port popup with current rates, a one-hour RX/TX chart and active problems | ✅ | ✅ |
| Host label, port order and number of columns | ✅ | ✅ |
| Localised into all 27 Zabbix display languages | ✅ | ✅ |
| High availability ready | ✅ | ✅ |
| 19 device layouts from 10 vendors, with external LED controls | ❌ | ✅ |
| Panel designer with JSON import, export and shared models | ❌ | ✅ |
| In-port sparklines, custom time periods, scaling and five chart styles | ❌ | ✅ |
| Custom LED for PoE or another monitored value | ❌ | ✅ |
| Popup rows from metrics, tags, macros and matching items | ❌ | ✅ |
| Device problems, severity filters and custom alert placement | ❌ | ✅ |
| Custom interface tags, logical interfaces, filters and uplink rules | ❌ | ✅ |
| Shared presets, Flat and Technical styles, grouping and custom colours | ❌ | ✅ |
| Port selection drives other widgets and an RX/TX graph (Zabbix 7.0+) | ❌ | ✅ |
| Licence | AGPLv3 | [Commercial](./LICENSE-PRO.md) |

## Requirements

|              |                                                              |
| ------------ | ------------------------------------------------------------ |
| **Zabbix**   | 6.0 · 6.2 · 6.4 · 7.0 · 7.2 · 7.4 · 8.0 - one package covers all |
| **PHP**      | 7.4 or newer                                                 |
| **OS**       | Debian/Ubuntu · RHEL/Rocky/Alma/Oracle/Amazon · SUSE · Alpine (Docker)         |
| **Editions** | FREE (AGPLv3) and PRO (commercial)            |
| **Data**     | Interface items tagged `component: network` and `interface: <name>` - the official SNMP and agent templates do this already; PRO supports custom mappings |
| **Languages** | All 27 Zabbix display languages - the widget follows each user's own language setting |
| **High availability** | Ready. Install the same edition on each frontend node. Shared panels and presets use the Zabbix database |

### Anything different on the older versions?

The Classic layout and current port details work across the supported range. The following differences depend on the Zabbix frontend.

- **Handing the selected port on to other widgets (PRO).** Widgets can refer to each other from Zabbix 7.0. On 6.0 - 6.4 a click on a port still selects it and opens its panel, but no other widget can follow it.
- **Collapsible sections in the dialog.** 7.0+ folds each section of the form away; on 6.0 - 6.4 the same sections are headed groups that are always open.
- **A time period taken from another widget (PRO).** 7.0+ offers Dashboard, Widget and Custom; 6.0 - 6.4 offer Dashboard and Custom.
- **Template dashboards.** From 6.4 switchMAX can be placed on a template's dashboard and draws whichever host the dashboard is opened for. The 6.0 and 6.2 template dashboards accept only Zabbix's own widgets.

Check panel bindings and graph references after importing a dashboard. FREE uses the Classic layout even when the source dashboard selected a hardware model.

## Support &amp; links

- **[Documentation / Wiki](https://www.initmax.com/wiki/switchmax/)**
- **[Product page](https://www.initmax.com/product/switchmax/)**
- **[Portal](https://portal.initmax.com)** - downloads, tokens, support tickets
- **[support@initmax.com](mailto:support@initmax.com)**

---

<div align="center">
<sub>FREE: <a href="https://www.gnu.org/licenses/agpl-3.0.html">AGPLv3</a> &nbsp;·&nbsp; PRO: <a href="./LICENSE-PRO.md">commercial</a> &nbsp;·&nbsp; © 2021-2026 initMAX s.r.o.</sub>
</div>
