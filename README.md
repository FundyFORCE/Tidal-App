# fvcom

fvcom is a Windows program for looking at the output of an FVCOM tidal model. It draws the current on the
model's own triangular mesh over satellite imagery or nautical charts, and reads the data from a file on this
computer or from a server over SSH, taking only the parts on screen, so a 10 GB file opens in seconds. The map
is centred on the Minas Passage, Nova Scotia, and can be moved anywhere the model covers. Beyond the map it is
a workbench for tidal-energy site work.

- Current speed and direction, depth-averaged or by sigma layer, with colour scale, contours and mesh.
- The current's direction as arrows or as streamlines.
- Time series, figures and a current rose for any cell.
- A bathymetry survey (GeoTIFF) as shaded seabed relief, with its depths beside the model's.
- Drifting tracers and spheres (plain, or standing for fish and marine mammals) moved by fluid forces,
  optionally working along chains of attractors.
- Moorings simulated with MoorDyn in the model's current: shape, loads and how they change with the tide.
- Five-beam ADCP files (Nortek `.ad2cp`): the measured flow through time and height.
- Tidal constituents fitted to ADCP records and model points.
- Site assessment: velocity and power density through a line, tidal turbines on it with their power and
  wakes, power export and money, an asset register, and deployment planning, phase by phase, with vessels,
  equipment and platforms.
- Recording to MP4, animated GIF or PNG frames, and screenshots, from the window or the command line.

![The viewer on the Minas Passage: current speed as colour and direction as arrows over satellite imagery, with the playback bar above](images/overview.jpg)

**Contents**

- Getting started: [Download and run](#download-and-run) · [Your first file](#your-first-file) · [Where to find things](#where-to-find-things)
- Data: [Opening data](#opening-data) · [The opening screen](#the-opening-screen) · [Servers without SFTP](#servers-without-sftp) · [Months of a run](#months-of-a-run) · [The data](#the-data)
- The map: [Controls](#controls) · [Base maps](#base-maps) · [Bathymetry survey](#bathymetry-survey) · [Plot Data](#plot-data) · [FORCE site layers](#force-site-layers) · [Streamlines](#streamlines) · [Time series](#time-series-at-a-cell)
- Particles: [Particles](#particles) · [Spheres](#spheres-motion-from-fluid-forces) · [Attractor chains](#attractor-chains) · [Layouts](#particle-layouts) · [Saving tracks](#saving-tracks)
- Moorings and turbines: [Moorings](#moorings) · [Turbines window](#turbines-window) · [Turbine groups](#turbine-groups) · [Power export](#power-export) · [Assets](#assets) · [Deployment planning](#deployment-planning)
- Measurements: [ADCP data](#adcp-data) · [Tides](#tides)
- Output: [Recording](#recording-video) · [Command line](#command-line)
- Help: [Speed](#speed-and-responsiveness) · [Troubleshooting](#troubleshooting)

## Download and run

Ready-built programs are on the releases page of the public repository,
[github.com/FundyFORCE/Tidal-App/releases](https://github.com/FundyFORCE/Tidal-App/releases). Each release has:

| File | What it is |
|---|---|
| `fvcom-<version>-x86_64-pc-windows-msvc.zip` | the program: one file, `fvcom.exe`, in a zip |
| the same name ending `.sha256` | the zip's SHA-256 checksum |
| `release.txt` | which build it is: tag, version, build number and commit |

1. Download the zip of the newest release (the top one).
2. Unzip it anywhere you like. There is no installer and nothing else to install.
3. Run `fvcom.exe` (double-click it, or start it from a terminal, where it takes the options in
   [Command line](#command-line)).

**If Windows warns about it.** The program is not code-signed, so Windows may say "Windows protected your PC"
the first time. Choose **More info**, then **Run anyway**. If the zip was downloaded in a browser, Windows may
also block what is inside it: right-click the zip, choose **Properties**, tick **Unblock**, then unzip it
(or run `Unblock-File` on the zip in PowerShell).

To check the download, compare the checksum PowerShell works out with what is in the `.sha256` file:

```powershell
(Get-FileHash .\fvcom-<version>-x86_64-pc-windows-msvc.zip -Algorithm SHA256).Hash
```

**What it needs**

- Windows 11, which is what it is developed and tested on. Other systems have not been tried.
- A graphics driver that supports DirectX 12 (see [Troubleshooting](#troubleshooting) if the window flickers).
- Internet access for map tiles, which are cached under `%LOCALAPPDATA%\fvcom\tiles`. Without it, places not yet
  cached show no imagery, but the data still draws.
- OpenSSH's `ssh` on your PATH, only for data on a server. It comes with Windows 10 and 11 (if `ssh -V` finds
  nothing, add **OpenSSH Client** under Settings › System › Optional features).

**Updating and removing.** To update, download the newer zip and replace `fvcom.exe`; your settings stay. fvcom
keeps its settings, saved layouts and assets, caches and downloads under `%LOCALAPPDATA%\fvcom`, and otherwise
writes only what you save or record, to the place you choose (recordings go to the folder set under **Video**,
or else the folder fvcom was started from). To remove it, delete `fvcom.exe` and that folder.

## Your first file

1. Start `fvcom.exe`. With no file named it opens on a screen asking you to choose the data to load.
2. Press **Load from this computer…** and pick an FVCOM output file (`.nc`). To use a server instead, press
   **Load over SFTP…** or **Load over SSH…**, sign in, browse to the file and press **Load**: see
   [Opening data](#opening-data).
3. The map shows the current at the file's first record. Press **Space** (or **Play**) to run the tide,
   drag the map to pan, scroll to zoom, and click a water cell to open its time series.
4. Press **K** for **Plot Data**: colours, contour lines, arrows, base map, seabed. The other windows are
   switched on by the buttons along the top and by keys, listed in [Controls](#controls).

A file needs the variables listed under [Opening data](#opening-data) and can be netCDF-4 or netCDF classic.
**Continue without data** shows the map with no model data, which is enough for the bathymetry survey, ADCP
files and moorings. From a terminal, `fvcom --file C:\data\output.nc` skips the opening screen, and
`fvcom --help` lists every option.

## Where to find things

| To | Open | Read |
|---|---|---|
| Change colours, contours, arrows or the base map; switch to power density | **Plot Data** (K) | [Plot Data](#plot-data), [Base maps](#base-maps) |
| See how fast and in what direction the water goes at one place | click a cell | [Time series](#time-series-at-a-cell) |
| Compare a survey of the seabed with the model's depths | **File > Load bathymetry survey…** | [Bathymetry survey](#bathymetry-survey) |
| Follow tracers or spheres in the flow | **Particles** (H) | [Particles](#particles) |
| See how a mooring sits in the current | **Mooring** (O) | [Moorings](#moorings) |
| Read ADCP measurements next to the model | **ADCP** (F) | [ADCP data](#adcp-data) |
| Fit tidal constituents | **Tides** (U) | [Tides](#tides) |
| Draw a line across the channel, place turbines, see their power and wakes | **Turbines** | [Turbines window](#turbines-window) |
| Follow power from turbines to the grid, with prices | **Power Export**, **Assets** | [Power export](#power-export), [Assets](#assets) |
| Plan an operation on the water, phase by phase, take bearings | **Deployment** | [Deployment planning](#deployment-planning) |
| Save or load turbines, moorings and other assets | **File > Save assets…**, **Load assets…** | [Saving and loading assets](#saving-and-loading-assets) |
| Record a video | **V**, **Video** menu | [Recording video](#recording-video) |
| Read data on a server | **File > Load SFTP…**, **Load SSH…** | [Opening data](#opening-data) |
| Script a picture or a recording | command-line options | [Command line](#command-line) |
| Read this guide in the program | **Help > Manual** | [Controls](#controls) |

## Opening data

The **File** menu along the top:

| Item | Does |
|---|---|
| **Load local…** | opens files of any kind fvcom reads, from this computer or a mapped drive: model output (`.nc`), moorings, saved assets, turbine files and particle layouts (`.json`), surveys (`.tif`), ADCP records (`.ad2cp`) and hourly loads (`.csv`). Each goes where it belongs, as the table below says |
| **Load SFTP…** | signs in to a server, browses its folders and opens any of those kinds of file there, through the server's SFTP service |
| **Load SSH…** | the same for a server that allows SSH but has no SFTP service: files are read by running commands on it ([details](#servers-without-sftp)) |
| **Load bathymetry survey…** | adds a GeoTIFF of seabed elevations, or a picture of the seabed, to the map ([details](#bathymetry-survey)) |
| **Save assets…**, **Load assets…** | save and load turbines, platforms and power components: [Saving and loading assets](#saving-and-loading-assets) |
| **Exit** | closes the program (a recording in progress is finished first) |

What opening each kind does:

| File | Result |
|---|---|
| `.nc` | the model output the map shows (streamed, below) |
| `.json` with moorings (`fvcom_mooring`, `fvcom_moorings`), turbines, a grid setup or saved assets | opens the **Load assets** window with the file's contents listed, to tick in and load alongside or in place of what is there |
| `.json` particle layout | drops the layout's particles on the map at the time shown (model output must be open first) |
| `.tif`, `.tiff` | the bathymetry survey, as **Load bathymetry survey…** ([details](#bathymetry-survey)) |
| `.ad2cp` | adds the records to the ADCP window, which opens (several can be chosen together) |
| `.csv` | reads an hourly load, to choose in the Assets window under a consumer's demand data |

The dialog offers all of them together, and each kind alone. From a server only `.nc` is streamed; any other
file is first **copied** to `fvcom`'s `downloads` folder (beside its tile cache, under
`%LOCALAPPDATA%\fvcom`) and then opened from there, as if it had been chosen with **Load local…**. A copy
in progress shows beside the file name in the menu bar.

Either way the file is **streamed**: only the parts being shown are read, so a 10 GB output opens in
seconds and nothing needs installing on the server (`fvcom` uses its SFTP service, or, for **Load SSH…**,
commands that every Unix server has).

Both netCDF-4 (HDF5) and netCDF classic (CDF-1, -2 and -5) files work. A file needs `lon`, `lat`,
`nv`, `h`, `siglay`, `Itime`, `Itime2`, `zeta`, `ua` and `va`; `u` and `v` are used for layers if
present. Cell time series and moorings need the netCDF-4 variables to be uncompressed (FVCOM's usual
output is).

- **Load SFTP** and **Load SSH** share one window, titled for the one chosen. It takes the server as
  `user@host`, an optional key file, an optional password and a folder (empty for your home folder). It
  connects only when you press **Connect** or Enter, or click a folder, never just because it was opened.
  After a connection that works it remembers the server, port, key file and folder, for both methods, in
  `sign_in.txt` beside the tile cache (`%LOCALAPPDATA%\fvcom`), and offers them next time; **Forget them**
  in the window clears the fields and deletes that file. Nothing is filled in on first use, and a run with
  `--screenshot` or `--record` neither reads nor writes it. Click folders to move around, pick a file and press **Load**, or
  double-click it. It uses the system `ssh`, so your keys, agent and `~/.ssh/config` apply.
- **Passwords:** keys are tried first; the password is used only if none is accepted. It is held in
  memory until fvcom closes, never written to disk or put on a command line. `ssh` gets it by starting
  fvcom as its "askpass" helper, through that process's environment, which other programs running as
  you could read. A refused password is not retried, to avoid locking the account.
- A **new server** must be trusted first: connect once with `ssh` in a terminal and accept its host key.
  One-time codes (two-factor) are not supported.
- Opening a file clears particles, attractors and the time-series panel, which belong to the old one.
  Plot Data settings are kept. If the new mesh is elsewhere, the map moves to it.
- A file that cannot be opened shows its real error: on the map for model output, and on the
  [opening screen](#the-opening-screen) for the other kinds.

### The opening screen

fvcom opens a file by itself only when the [command line](#command-line) names one: `--file`, or `--server`
with `--path`. Otherwise it starts on a screen with its name and version and five buttons, in place of the
map and its controls (the menu bar stays). It connects to nothing and reads nothing until one is pressed:

| Button | Does |
|---|---|
| **Load from this computer…** | the same file dialog as **File > Load local…**; cancelling returns to the screen |
| **Load over SFTP…**, **Load over SSH…** | open the sign-in window for that method (above); closing it returns to the screen |
| **Continue without data** | shows the map with no model data. It says "No FVCOM data loaded" and names the **File** menu items to use; everything not tied to a model file, such as the basemap, moorings, ADCP and bathymetry, still works |
| **Exit** | closes the program |

Once a file of any kind fvcom reads is chosen the screen goes, and the program behaves as when that file is
opened from the File menu. A file that cannot be opened keeps the screen and says why. Options such as
`--adcp` and `--mooring` still take effect behind it. `--server` without `--path` (or `FVCOM_SERVER`) only
fills in the sign-in window; the screen shows.

### Servers without SFTP

Some servers allow SSH but have no SFTP service, so **Load SFTP…** fails (the message then suggests this
one). **Load SSH…** reads such a server by running commands on it instead: one `ssh` connection runs a small
`sh` program that reports a file's size, lists a folder and copies byte ranges out of a file with `dd`.
It needs only a POSIX shell with `dd` and `ls`, which any Unix server has, and writes nothing on the server;
if one of them is missing the message says which. Everything is read the way the window was opened: the
folders, the map, cell time series, layer snapshots, other months of the run, copies of smaller files and
demand data. `--ssh` does the same from the [command line](#command-line) for a file given by `--server`
and `--path`.

- The model output is still streamed by byte range, never copied whole, and files over 4 GiB work. Many
  ranges are asked for at once over the one connection, and ranges that lie close together are read as one.
- It is **slower than SFTP**, most of all for a cell's time series, which asks for many small ranges
  scattered through the file: each is a `dd` the server starts. Use SFTP where the server has it.
- Keys, passwords, the port, the host-key check, the limit on logins at once and the retries are
  the same as for SFTP. Text the server's login scripts print is ignored, but a login script that
  keeps running or asks questions will not work.
- A folder or file name with a line break in it cannot be read this way.

### Months of a run

Each file holds one month. Where files are laid out as the runs are,
`<year>/<year>_month_<n>/output/…`, fvcom goes from one month to another:

- choose it in the **month drop-down** in the playback bar (this year's months, and the ones either side);
- step past an end of the month (← →, or the ±10 min buttons);
- play past its end, with no particles on the map (with particles, playback stops there);
- click a time outside it on an [ADCP](#adcp-data) plot.

One month is open at a time, so the time slider, a cell's series, mooring runs and power through the file
cover that month. On changing month particles and attractors are cleared; moorings, turbines and the
cell whose series is open stay, and are read again from the new file. A month that cannot be opened
leaves the one before, and the map says so. Recording stops at the end of the month, and layer
snapshots do not change month.

## Controls

The **File**, **Video** and **Help** menus are at the very top, with the name of the open file. Below them are the
**Particles**, **Mooring**, **ADCP**, **Tides**, **Turbines**, **Power Export**, **Assets**, **Deployment** and
**Plot Data** buttons, **Minas Passage** and the amount of data streamed, then the playback bar: Play/Pause,
10-minute steps, the time shown, Record, the month drop-down (for a file in a run's month folders), playback
speed and the time slider. The far right of these bars is always the sky at the model's time as seen from the FORCE visitor
centre, facing south: the sun, the moon with its phase, and
where each goes in the hours around. In a window too narrow for them, the buttons wrap onto further rows.
A window let go near an edge of the map snaps against it.

**Help > Manual** opens this guide, the wake models' pages, the mooring files' page and the project's front page in a
window of their own. Under a heading that describes part of the app, **Show in the app** brings the main window
forward, opens that part and outlines it for a few seconds.

| Action | Input |
|---|---|
| Pan / zoom | drag / scroll or pinch; double-click zooms in |
| Play or pause | space |
| Step 10 minutes / 1 hour | ← → / shift + ← → |
| Depth average / sigma layer 1 or 2 | 0 / 1 or 2 |
| Plot Data window | K |
| Change base map | B |
| Direction (arrows or streamlines) / mesh edges | A / M (edges appear once zoomed in) |
| Back to Minas Passage | R |
| Cancel placing an asset, the compass or a vector in the deployment plan | Esc |
| Drop the compass; move it | Deployment window › **Compass**, then click the map; do it again |
| Vector from the compass / copy of a vector | right-click the compass's centre, then click the map / right-click the vector, then click the map |
| Point on a vector | left-click the vector |
| Speed, direction, position | hover over the map |
| Time series at a cell; close it | click the cell; × or Esc |
| Particles window | H |
| Moorings window | O |
| ADCP window | F |
| Tides window | U |
| Choose a mooring; move it | click its mark; drag it |
| Drop a tracer / sphere | P / S then click (Esc stops); right-click drops the last kind chosen |
| Add attractors to a chain / remove the last | T then click each (T or Esc finishes) / X |
| Select a particle | click it |
| Clear particles | C |
| Show or hide the data table; move it | D; drag it |
| Record, start or stop | V |

Keyboard shortcuts are off while you are typing in a value box. Playback never runs ahead of the data:
on a slow connection it waits. Without particles it goes on at the end of a month into the
[next](#months-of-a-run), or loops where there is only the one file; with them it stops.

### How the windows work

All the windows are laid out alike:

- A **drop-down** is framed and tinted blue, with a blue arrow, and so are the **File**, **Video** and
  **Help** menus.
- A **section** of a window opens and shuts at the bar with its title.
- An **i** in a blue circle holds the explanation of what it stands beside: rest the mouse on it. Many
  settings explain themselves the same way when the mouse rests on their name or box.
- What stays written out is what is needed at a glance: figures, short notes, **amber** for what needs
  attention or what to do next, and **red** for what has gone wrong.

## Base maps

Choose the map under the data in **Plot Data**, with **B**, or with `--base`.

| Base | What it is | Where |
|---|---|---|
| Satellite (default) | Sentinel-2 cloudless | everywhere |
| Nautical chart (`--base chart`) | Canadian Hydrographic Service electronic charts, served by DFO, over the satellite imagery | charts in Canadian waters, including Minas Passage; imagery elsewhere |

- Canadian chart soundings are in metres (a small subscript is tenths). They are measured from **chart
  datum**, near low water, while the model's depths are relative to mean sea level, so the two differ by
  several metres in the Minas Passage.
- Licences: Canadian charts contain information licensed under the
  [Open Government Licence - Canada](https://open.canada.ca/en/open-government-licence-canada); the
  [service](https://open.canada.ca/data/en/dataset/12b769c8-48b8-4562-80fb-4a2e5ee9b45b) is not for
  navigation. Satellite imagery: [Sentinel-2 cloudless](https://s2maps.eu) by EOX (contains modified
  Copernicus Sentinel data 2016 & 2017), CC BY 4.0; its resolution is 10 m, so it blurs when zoomed far
  in.
- Each base map keeps its own **opacity** for the speed colours; 0 leaves only the arrows. Arrows turn
  dark on charts.
- Tiles are cached on disk; charts are fetched again after a week. **Not for navigation.**

![Nautical chart under the current arrows, with depth soundings and chart symbols](images/chart.jpg)

*Nautical chart base map.*
## Bathymetry survey

A survey of the seabed can be laid between the base map and the currents: elevations drawn as shaded,
coloured relief to compare with the depths the model uses, or a colour picture of the seabed drawn as
it is. One file is shown at a time. Load it with **File > Load bathymetry survey…**, the
**Seabed** tab of Plot Data, or `--bathymetry`. It is read from this computer; nothing is uploaded.

**What it reads:** a GeoTIFF in Web Mercator (EPSG:3857 or 900913), in metres, of either kind below.
Other projections are refused: reproject them first. The whole grid is held in memory, about 5 bytes a
cell.

| Kind | Bands | What you get |
|---|---|---|
| **Elevations** (negative below the datum) | one, of numbers | shaded relief, colour key, survey depths |
| **Colour picture** (shaded relief, drawn interpretation) | three or four, colours 0 to 255 | the picture. **No depths**: colours are not turned back into numbers |

Every picture is noted as simply a picture holding no referenceable information: in the message when
it loads, under the map's title and on the Seabed tab (behind the mark beside its note). This goes by
what the file holds, not its name.

A fourth band marked as opacity is honoured. A picture without one has the black filling the corners
around a tilted sheet cleared (black reaching in from an edge). Its white background can be left out
with **hide white** on the Seabed tab.

A single-band file of something else, such as seabed slope, is read as elevations: the map warns that it
does not match the model's seabed and shows its stored values.

### Where depths come from

| | Source | Used for |
|---|---|---|
| **MODEL mesh** | `h` in the FVCOM output | currents, particles, routes and the time series. A survey never changes these |
| **SURVEY file** | the GeoTIFF | the relief, its colour key and the readout's survey lines. Display only |

With a survey loaded the map says so under its title, the second colour key is marked **SURVEY**, and
hovering lists both:

```
Seabed below mean sea level:
  MODEL mesh: 40.8 m
  SURVEY: 40.6 m  (stored -33.92, datum 6.64 estimated)
Surface level (model): +2.86 m
Water depth now: model 43.7 m · survey 43.4 m
```

**Datum.** A survey's zero is rarely the model's mean sea level, and fvcom reads no vertical datum from
the file. It estimates the difference as the median of (survey elevation + model depth) over the mesh
nodes on the survey, and shows how many nodes there were and how closely they agree:

`survey depth below mean sea level = datum − stored elevation`

- If fewer than half the nodes lie within 0.5 m of the median, the estimate is not used: the map warns
  that the file does not match the model's seabed and shows stored values, not depths. The same happens
  with fewer than 50 nodes on the survey.
- A datum you know can be entered **by hand** on the Seabed tab, or with `--datum`.
- An estimated datum makes the survey **not an independent check** of the model's depths on average:
  only local differences mean anything. Where the model was built from the same survey, agreement says
  nothing about either one's accuracy.
- Neither source is for navigation.

### Seabed tab

| Setting | |
|---|---|
| show relief (or picture), **Zoom to survey** | |
| Relief (or picture) opacity | default 95 % |
| Current colours | their opacity while the seabed is shown (default 25 %), so they do not hide it |
| Shading, grey | elevations only: strength of the north-west lighting; grey instead of colour |
| Datum | elevations only: from the model, or by hand |
| hide white | pictures only: leave out the white background (off at first) |

The colour key spans the 1st to 99th percentile of the survey; `−` and `+` at its ends mean that and
beyond. The survey is not remembered after closing, and is not part of particle layouts.

For the 0.4 m survey of the FORCE site (3.4 km²) the estimate is 6.64 m from 13,249 mesh nodes, 87 %
within 0.5 m. Reading it takes well under a second and about 230 MB of memory.

```powershell
fvcom --bathymetry C:\data\Bathy_04m_EPSG900913.tif --lon=-64.4225 --lat=45.3655 --zoom 14.6
```

## Plot Data

Press **K** (or **Plot Data**). The top of the window sets what is plotted; a tab below holds each
thing drawn with it. A dot on a tab means that layer is on. The legend follows the colour settings.

<img src="images/plot-data-window.jpg" width="340" alt="The Plot Data window on its Contours tab">
| Part | Settings |
|---|---|
| Top | variable (current speed or [spatial power density](#power-density)), depth average or sigma layer, base map, fill opacity |
| **Colour** | colour map, range (**Fit** sets the top so 99 % of the water on screen is below it), steps (continuous or 4 to 40), reverse, smooth shading |
| **Contours** | on/off, interval, colour, width and opacity, line style, heavier every Nth line, labels and their size |
| **Arrows** | on/off (A), drawn as arrows or [streamlines](#streamlines), colour, width and opacity, length and spacing, hide below a speed, same length, filled heads |
| **Mesh** | on/off (M), colour, width and opacity, line style; edges appear once zoomed well in |
| **Seabed** | the [bathymetry survey](#bathymetry-survey): load, show, opacity, shading, datum |
| **Site** | the [FORCE site layers](#force-site-layers): berths and Crown lease area |

- **Reset this tab** restores one tab's settings; **Reset all** restores the first four (the seabed's go with the
  survey). Neither switches layers on or off, or changes the variable, base map or opacity.
- Line **colour** is automatic, by speed (with its own colour map), a named colour, or any colour from
  the swatch beside it.
- Colour maps: Plasma (default), Viridis, Inferno, Cividis (colour-blind safe), Turbo, Blues, Greys.
- Shading and contours use values at the mesh corners, the average of the surrounding triangles, so
  they are slightly smoother than the model's triangle values; the hover readout always shows those
  exact values. Settings last until `fvcom` is closed.

```powershell
fvcom --colormap viridis --smooth --bands 8 --contours 0.5 --vmax 3
```

![Stepped colour scale with labelled contour lines of speed](images/contours.jpg)

*Eight colour steps, smooth shading and labelled contours (Viridis).*

![Close view showing the triangles of the model mesh under the arrows](images/mesh.jpg)

*Mesh edges, zoomed in.*
## FORCE site layers

The **Site** tab of [Plot Data](#plot-data) puts the FORCE tidal site on the map, each part a layer of its
own, off until ticked: the **berths** (**View all berths**, or each berth by its own box) and the
**Crown lease area**, whose outline the source file marks as inferred. Names can be left off. The tab lists the positions, and **Copy all positions** puts every
corner on the clipboard as CSV. The [export cables](#export-cables) are on the same tab. All the positions
are built into the viewer from
assets/site/force_berths_cables.geojson; to change them, replace
that file and build again.

**Berth outlines** and **Lease area outline**, under their layers, set how each is drawn:

| Setting | Choices | Berths | Lease area |
|---|---|---|---|
| Colour | its usual colour, one from the list, or any from the colour picker | amber | white |
| Width | 0.5 to 12 points | 2 | 2 |
| Opacity | of the line and its dark edge | 100 % | 100 % |
| Line style | solid, dashed or dotted | solid | dashed |
| Dark edge | a dark border that sets the line off from the map | on | on |
| Fill | tint inside the outline, in the same colour, up to 80 % | none | none |

**Reset this tab** puts both back as above and turns the names on, leaving the layers that are on. Like the
other Plot Data settings, these last until the viewer is closed.

### Export cables

Below the layers on the Site tab are the FORCE site's four export cables. **View all cables** shows them
all; otherwise each cable's **route** and its **ends** are switched on separately; they stay on the map with the window shut.
Squares are beach vaults, circles cable terminations, triangles main anchors and crosses grappling anchors,
and resting the cursor on one gives its name and position. Cables are named once zoomed in.

The ends and anchors, 14 in all, are **assets** of the viewer, listed in the window with **Show** to take the
map to one. While **Offer their ends to the deployment plan** is ticked (it is to begin with) they are offered in the
[deployment plan](#deployment-planning)'s **Add asset** picker, like moorings and turbines, so that
they can be added to a phase, measured from and focused on. **Copy cable positions** puts every route point,
end and anchor, under **Cable end assets**, on the clipboard as CSV.

## Power export

The **Power Export** button opens the window that says **when and where power goes from a substation**, what it
is bought and paid for, and what that comes to. (The cables' routes are shown from
[Plot Data](#export-cables).) Its substations, grid connections and battery banks are those of the
[Assets](#assets) window; with no substation yet, the window offers to **add one before a grid connection**,
which takes over what sent to it. What it works from, and what is left out, is set out in
docs/power-dispatch.md.

### Figures as the playback runs

Graphs and totals of power and money fill **as the playback runs**: from when **Play** is pressed, each record
shown is worked out as it comes, and nothing is read through beforehand. The graphs start at that record and
their time axis doubles as they fill. While anything is being followed, playback shows every record, so at the
fastest speeds it is no quicker than they can be drawn.

- Type a number of hours in **Graphs show the last** to see only that much time: the graphs fill up to it, then
  scroll to keep the latest record at the right. **all** (or 0) shows the whole run. It changes only what is
  drawn: totals and money are still of the whole run, and CSV copies hold all of it.
- Pausing and playing on carries the run on, as does stepping to the next record. Playing from anywhere else,
  going back, the file looping round, or a change to the turbines starts it again, as does **Start again**.
  Changing rules, prices or banks does not: the run is worked through again with them.
- Totals, money and the yearly tariff step count from the run's start, and each bank starts it with what is
  entered for the start. Times the run has not been through show what is happening at the instant only.

Choose **of the whole file** (at the top of the Power Export window, the Assets window's Power and Register
tabs, and the Turbines window's graphs) to read the file where each turbine stands and have every record at
once.

### When and where power goes

On the **Substations** tab choose one. **Connections** sets where it **sends on to**, the other grid
connections it **also supplies** (each by a direct transfer or a cable of given figures, under **Cables from
it**) and its battery banks.

**When and where its power goes** is either **the usual order** or **your own rules**. The usual order sends
each grid connection what it needs, then charges the banks with what is left, and discharges them to a grid
connection that is short. Where it sends on to something that is not a grid connection, that takes what is left
after the grid connections, before the banks.

Your own rules are **steps** taken from the top at each record, and **if / else if / else** blocks, which hold
steps and further blocks, up to six deep. A step is one of:

| Step | What it does | How much |
|---|---|---|
| **Send power to** a connection | puts power not yet placed into it | all it wants; a share of what is left; no more than so many MW; **what comes in from** an asset |
| **Charge** a bank, or every bank | fills it from power not yet placed | all it can take; a share of what is left; no more than so many MW; **what comes in from** an asset |
| **Discharge** a bank, or every bank, to a connection | covers what that still lacks | all that is lacking; a share of that; no more than so many MW |
| **Stop here** | ends the rules | |

A condition reads as a sentence: *if* **power in from** *an asset* **is over** *0.5 MW*. It is held against a
figure that **is over**, **is at least**, **is under**, **is at most**, **is between** two values or **is
outside** them; the value may be typed in, or be **another figure** in the same unit (power in from a turbine
against the demand at a grid connection, say). A block's conditions must **all hold**, or **any one will do**.

| Figure | |
|---|---|
| **power in from** an asset upstream | what arrives by its join where it sends straight to the substation; for one further off, such as a turbine behind a cable, that one's turbines' share of what arrives, in proportion to what they make |
| **all power arriving**, **power not yet placed** | at the substation |
| **still lacking at** a connection | what it still needs as the step is reached; not known for one that takes all |
| **demand**, **demand level**, **price** at a grid connection | the level is 0 % at the least load of its demand data and 100 % at the greatest |
| **how full** a bank, or every bank | |
| **hour**, **month**, **day of the week** | by the Atlantic clock |

Beside each condition is what its figure stands at **now**, where the steps before it do not change it. The
branch taken at the map's time is marked **(taken now)**. A step that takes **what comes in from** an asset
takes that much once, however many steps ask. **Start from an example** writes rules that go by the power in
from one asset, or that store power while a grid connection's demand level, or price, is low and give it back
while high.

How they are followed:

- sending never gives a grid connection more than it still needs, counting what reaches it by other ways; one
  that needs **all that arrives** takes whatever is sent;
- a discharge to one that takes all gives the most the banks can, which is how stored power is sold when a price
  is high;
- a bank does not charge and discharge in the same record, and keeps within its rates and what it holds;
- what no step takes is **held back** at the substation, unused;
- a condition on a figure that is not known, such as a demand outside its data, **does not hold**, either way,
  and nothing is sent to a connection whose need is not known. Under the usual order such a record is left
  alone altogether, banks included.

A substation with no banks, no other grid connection to supply and no rules of its own passes on what arrives as
it stands. **What comes of it** shows what comes in from where and goes where, now and in total, with graphs of
the substation, of what comes in from each asset upstream and of what its banks hold.

### Prices and money

On the **Prices** tab:

- **What the turbines' power is paid**: a price in $ a MWh, with, if wanted, **another rate past** so many MWh in
  a calendar year, counted over all turbines together from the start of the figures through time. **A turbine's own price**
  takes the place of that for it, and is saved with the turbines. **Nova Scotia developmental tidal tariff,
  2013** enters $530 a MWh and $420 past 16,650 MWh, as then ruled: check what applies to a project now.
- **What grid connections pay** for what each takes: **one price**, or **a price that follows its demand**, from
  a low price at the least load of its [demand data](#demand-data) to a high one at the greatest, along
  `low + (high − low) × level^curve`. A curve of 1 rises evenly; above 1 the price stays low longer and climbs
  late. The starting figures (60 to 200, curve 2) are **placeholders** of no tariff or market. Demand level is
  of the whole span of the data, so a summer file stays in its lower part.

The **Money** tab gives what each grid connection pays and what is paid for the turbines' power, in total (since
Play, or through the file) and at the time shown, the difference, each turbine's share, a graph of the money as
it builds up and the records as CSV. Energy taken at a time with no price is counted apart. What is paid for the turbines is for
all they make, whether or not it is sold.

## Assets

The **Assets** button opens one list of all the hardware the viewer knows of, whichever window made it, with
what is written about each, what it is joined to, and where the turbines' power goes.

### What is an asset

| Kind | Where it comes from |
|---|---|
| Turbines and platforms | placed on a line in the [Turbines window](#turbines-window) |
| Anchors and junctions of floating turbines | their [moorings](#floating-turbines) |
| Anchors, junctions, floats, surface buoys, instruments and acoustic releases | the moorings in the [Moorings](#moorings) window that are on the map |
| ADCPs | [records](#adcp-data) whose instrument has been put on the map |
| Export cables, their terminations, beach vaults and anchors | the FORCE [site](#export-cables) |
| Substations or hubs, grid connections, battery banks, buoys, anchors, instruments and others | added by hand on the **Add** tab, by clicking the map or typing a position |

On the **Register** tab choose an asset from the list (or click an added one on the map). It shows what is
known of it, **Show** takes the map to it, and **Plan around it** adds it to the phase
shown in the [deployment plan](#deployment-planning), at its position here, and makes it the focus. Under **Properties** write its make and model, serial number, mass,
notes and any other properties as names and values. These are a record only: no solution uses them.
**Copy as CSV** puts the whole list on the clipboard.

A turbine, a platform, and anything power reaches has a **Power** section: what it makes or passes on in the
record shown, its rating, and over time the energy, the mean and greatest power, the capacity factor
and a graph. Click the graph to show that time. These need the turbine's
[coefficients](#turbines). The figures over time are those of the
[playback as it runs](#figures-as-the-playback-runs), unless the whole file is chosen.

### Joining assets

There are two kinds of join.

- **Power** goes one way, from each asset to one place at most. Only these can be made:

| From | To |
|---|---|
| a platform, or a turbine on its own | a cable termination, or a substation or hub |
| a beach vault | a substation or hub, or a grid connection |
| a substation or hub | a cable termination, another substation or hub, or a grid connection; it may also [supply](#when-and-where-power-goes) further grid connections |
| a battery bank | the substation it is [at](#grid-and-battery-banks) |

  Each export cable carries power from its termination to its beach vault by itself, and a turbine on a
  platform sends its power by the platform. A join that would bring power round in a loop is not offered. Set
  **Sends power to** under **Power connections**, or on the **Power** tab press **Join each to the cable of
  its berth** to send every unjoined turbine and platform to the cable serving the berth it stands in.
  The list also offers **a new grid connection** where one may be joined to. Each join is **carried by** one of
  two: **a direct transfer**, lossless, in which all that is sent arrives (what a new join starts as, for
  linking a system to a cable, substation or grid), or **a cable of given figures**, with its voltage,
  resistance, power factor, rating and length, which can start from the export cables'.
- **Cables and lines** run between any two assets, such as an anchor and a buoy: **Run a cable to…** under
  **Cables and lines**, with a length (0 takes the distance over the ground) and a note. Nothing is solved for
  them. A mooring's own lines are listed there already.

Joins are drawn on the map, power as yellow dashes and cables as pale lines; a **complete path**, from a turbine
or platform all the way to a grid connection, is highlighted in **solid green**, the banks of substations on it
with it. They stay with the window shut
unless **Show on the map** is unticked. The [deployment plan](#deployment-planning) offers the anchors of
floating turbines and the assets added by hand in its **Add asset** picker.

### Power through the cables

The **Power** tab gives for each export cable what feeds it, what goes in and comes ashore now, the greatest
going in, the energy ashore through the file and the records in which it is over its rating; then the grid
connections and battery banks, and anything that receives power but sends it no further.

What arrives is the sum of what is sent, less what each cable loses. A cable's electrical figures are its
voltage, the resistance of one phase per km, power factor, rating and length. The heating of three phases is
taken off, `P² R / (V pf)²`, record by record. The export cables start with the published **34.5 kV** and
**16 MW** and **no resistance**, none having been found published, so **nothing is lost in them until one is
entered**; their length is that of the route in the site's file, which leaves out slack. Direct transfers lose
nothing, and neither do cables of given figures until a voltage and a resistance are entered. Nothing is cut
back at a rating, and transformers and reactive power are not modelled.

### Grid and battery banks

A **grid connection** is where the power is meant to end up. **Add a grid connection and send the beach vaults
to it**, on the **Power** tab, makes one ashore among the vaults and joins them to it by direct transfers; move
it to where it is. It **needs all that arrives**, **no more than** the MW entered for it, or what it takes
[from demand data](#demand-data).

A **battery bank** is at a **substation** before the grid, not at the grid connection. Add one from a substation
(**Add a battery bank**, here or in the [Power Export](#power-export) window), or on the **Add** tab, where it
goes to the nearest substation. The substation's [rules](#when-and-where-power-goes) say when it is filled and
when it gives back. A file saved when banks backed a grid connection directly is loaded with a substation
put before that connection to hold them.

A bank has a capacity (MWh), the most it takes in and gives out (MW), a round trip efficiency, half lost each
way (as its square root), and what it holds at the start. A new one starts with 2 MWh, 0.5 MW each
way, 90 % and empty: **placeholders** of no product. The banks do not age, lose charge
standing or use power of their own. Under the usual order, a grid connection that needs all that arrives leaves
nothing for them.

The grid connection, substation and each bank show what they are doing at the map's time, the energy over time
and a graph; the **Power** tab lists them together, and **Copy the series as CSV** gives every record. What a
bank holds rests on all that went before in the [run](#figures-as-the-playback-runs), or in the file.

### Demand data

With **Needs: from demand data**, a grid connection needs a **share of a series of load through time**: NS
Power's hourly total load for the whole of Nova Scotia. **Fetch from the server** brings the cleaned file
named under **The file on the server** (empty at first: type its path), with the server of the file open or
the one last signed in to; the button waits, and says why on hover, until there is a path and a server;
**Open a file…** takes one from disk. Its columns `timestamp_hour_ending_local` (Atlantic clock time) and
`load_mw` are used. A copy is kept in `fvcom\power_data` in the local application data folder, under the
file's name, and read when a grid connection asks for it; fetch again for newer months.

- The share starts at **100 %**, the whole province, which is far more than the 64 MW the four export cables
  can carry, so such a connection takes all that arrives and nothing is left for banks. Enter a smaller share,
  or the peak in MW it should come to, for a part of the network. The data says nothing of any point on it.
- Each record takes the load of the hour it falls in, turned to UTC by Atlantic time's rules. Outside the
  hours the file holds (the 2026 file as fetched on 5 December 2026 has January to August) the need is **not
  known**, and nothing is counted as needed, taken or short. **Outside these hours, take the same date and time
  of the data's year** stands the data in for a file of another year; days of the week then do not line up.
- The window shows the need now and, through the file, the energy needed, met by what arrived, met from the
  banks and **short**, with the need on the graph and in the CSV.
- A saved file holds the series' name and the share, not the data. While the data is not there the window
  says it is not available, and the constant need entered before, if any, holds.

**Turbines, platforms, substations, grid connections and battery banks**, with their figures and joins, **last
only while the app is open** unless saved ([Saving and loading assets](#saving-and-loading-assets)): none of them
is loaded by itself. Everything else is
kept as it changes in the site's register, `fvcom\assets.json` in the local application data folder. A mooring's assets
are known by its name, so renaming a mooring leaves what was written of it behind.

### Saving and loading assets

Turbines, platforms, moorings and power components are saved and loaded in one place, the **File** menu.

**File → Save assets…** lists everything loaded, with a tick for each: platforms (with their turbines,
moorings and coefficients) and turbines standing alone, with their line; substations, grid connections (with
needs, demand data and prices), battery banks and rules; the moorings of the [Moorings window](#moorings) that
are on the map, with their floats, buoys, motors and what is written of their parts; buoys and the other assets
added by hand; each export cable's figures; and the tariff. **turbines only**, **moorings and buoys only** and
**power components only** tick one kind, and **and what
they send through** or **and what sends to them** add what is joined to those ticked, with the banks at their
substations. What is ticked is saved in one file, under a name or to a file of your choosing, with every
connection to or from it. What a connection leads to and is not saved is noted, to be found again.

**File → Load assets…** lists the saved files. **Open** one to see what is in it, tick what to bring in, and
choose how:

| Choice | What happens |
|---|---|
| **Add to what is loaded** | what is brought is added under new numbers where needed, with its rules and connections following. Turbines keep their places on the ground: those on the line already there join its group, and those on another line come in as a group of their own |
| … **update it** | something already here (a turbine, platform or mooring standing within 1 m, a mooring of the same station, or an added asset known by its mark or its name and place) takes the file's figures and connections |
| … **keep it** | it stays as it is; only connections it lacks are made |
| … **add a copy** | the file's is added besides, in the same place |
| **In place of what is loaded** | turbines brought replace all turbines and moorings brought all moorings; substations, grid connections and banks brought replace all of those; other added assets likewise |

A connection that changes where something sends is said after loading, as is one left out because its turbine
is neither in the file nor loaded, or because the power would come round to where it started. **Put back what
was there before loading** undoes the last load.

Files are JSON, in `fvcom\setups` under the local application data folder (`%LOCALAPPDATA%`). Turbine files,
grid setups and mooring files saved by earlier versions (`fvcom\turbines`, `fvcom\grids`, `fvcom\moorings`) are
listed and load the same way; older versions of the app do not read the new files. Figures worked out from the
model are not saved. The Moorings window has no saving of its own.

### Assets in mooring files

What is written of a mooring's anchors, junction, float or buoy and release under **Properties**, and the
cables run to them, is saved with the mooring when it is ticked in **Save assets**, and comes back with **Load
assets** (or `--mooring`), even where the mooring is numbered differently. A cable to something added by hand
that is not in the app is listed as not available and takes up again once it is; one to a turbine that is not
loaded is left out and listed: load the turbines, then the file again. A file with such things in it does not
open in older versions.

### Connections not available

A saved file also notes what is at the far end of each of its connections: its name, kind and place.
Where that is not in the app when the file is loaded, a short note says the connection **is not available**,
in the **Load assets** and Turbines windows and on the **Power** tab, and everything else works as usual. The connection is
kept, carries nothing, and is saved again; it takes up again by itself once what it leads to
is there, from a loaded file or mooring. An asset added by hand is known again by a mark of its own, or
failing that as one of the same name and kind within 25 m of where it was, never by its number alone. A turbine
file saved before these notes were kept goes by the number.

## Streamlines

The current's direction can be drawn as **streamlines** instead of arrows: lines that run along the
current everywhere, with arrowheads showing which way. They show eddies and the shape of the flow at
a glance. On the **Arrows** tab of [Plot Data](#plot-data), choose **Draw as: Arrows** or
**Streamlines**; **show current direction** (or **A**) turns either off.

![Streamlines close to the shore, with small eddies behind a headland](images/streamlines.jpg)

*Streamlines of one 10-minute record, with eddies along the shore.*

| Setting | Arrows | Streamlines |
|---|---|---|
| Colour (automatic, by speed, or any), width, opacity | the same setting for both | |
| Spacing | between arrows | between lines |
| Hide below | no arrow in slower water | lines end in slower water |
| Filled heads | arrow heads | the heads along the lines |
| Length, same length | yes | not used |

- Each record's lines are a picture of **one instant**, not the paths water takes: the flow changes
  while the water moves. For paths, use [particles](#particles). The map title says so.
- During playback and in recordings each record is traced in turn, so lines can shift from one to the
  next. Tracing takes about 30 ms a record, so the fastest playback speeds may be less smooth than
  with arrows.
- Panning or zooming traces them again for what is then in view, so zooming in shows finer detail.
- Lines follow the direction (colour them by speed to show that too), end at land, and an eddy is
  drawn round once. Velocities are interpolated between mesh corners, as for particles.
- `--streamlines` starts with them; `--arrow-colour` and `--arrow-spacing` apply to them too.

```powershell
fvcom --streamlines --arrow-colour scale
```

## Time series at a cell

Click a water cell (when not dropping particles or adding attractors) and a window opens for that
cell, which is outlined on the map. Drag it wherever it suits; close it with × or Esc, and click another
cell to change it. It opens at the right, moving the map if it would hide the cell.

![The series window over the map: figures and plots of water depth, speed and velocity components over a day](images/time-series.jpg)

*A day at one cell. The ringed cell on the map is the one plotted; the white line is the time shown.
The current rose is below the plots.*
- **Data:** depth-averaged velocity and surface elevation (the mean of the cell's three corners), at
  every record of the file that is open, and no other.
- **Deployment:** this window is independent of the [deployment plan](#deployment-planning), which has its own
  window and streams its own cell, at its focus, for the depth and tide directions. Opening, changing or closing the
  time series does not change the plan.
- **Streaming:** only the cell's own values are fetched (about 125 KiB for a month, plus the file's
  index). The plots fill as they arrive.
- **Water depth:** the model's still-water depth plus the surface elevation. The dashed line is the
  depth at the mean water level of the whole file.
- **Plots:** water depth, current speed, and east and north velocity. They share one time window, one
  pointer and one height, so a change on any of them applies to all. Over long spans each pixel column
  shows the range of its samples.

| In a time plot | Does |
|---|---|
| Click | moves the map to the flow of that time; particles stay where they are |
| Drag the white line | scrubs the map through time |
| Wheel (or pinch) | zooms the time window about the pointer |
| Drag elsewhere, or sideways wheel | pans |
| Double-click | shows the whole file (the first click also picks that time) |
| Drag the bar under a plot | changes the height of all three |

- **Show:** 2 days or 2 weeks around the time on the map, or All. The figures and the rose always cover
  the window the plots show. If the map's time leaves the window (playing, or the time slider), the
  window follows. The window and sizes are kept from one cell to the next.
- **Size:** drag the window's edges; the plots widen with it. Scroll it with the wheel anywhere outside
  the time plots.
- **Figures:** mean, 95th percentile and peak speed, the direction of the peak, mean kinetic power
  density (mean of ½ρU³ with ρ = 1025 kg/m³, from 10-minute mean velocities), and mean, least and
  greatest water depth.
- **Current rose:** the share of the time the water flows **toward** each of 16 directions, split by
  speed. Hover for a direction's total; drag the bar under it to resize it.

```powershell
fvcom --time 1800 --point=-64.42,45.358
```

## Particles

**Particles (H)** opens a window for tracers and spheres; drag it wherever it suits. The keys work
with it closed too.

| Tab | What you do there |
|---|---|
| **Drop** | pick **Tracer** or **Sphere**, set it up, press **Drop** and click the water (right-click drops too) |
| **Attractor chain** | choose who the chain is for, press **Add attractors to chain** and click the water in order; remove or set circles |
| **On map** | every tracer and sphere; select one to change its speed or thrust or remove it; reset to start positions; remove all; track fade; data table |
| **Layouts** | save the arrangement by name and drop it again: [particle layouts](#particle-layouts) |
| **Advanced** (folded, under each tab) | tracer time step, sphere force step, route depth |

<img src="images/drop-window.jpg" width="340" alt="The Particles window on its Drop tab, set to drop spheres">
A quick run: choose a kind on **Drop** and click the water; click a few attractors on **Attractor
chain**; press **Play**.

- Settings on **Drop** apply to the particles dropped from then on. Change one already on the map on
  **On map**. **Esc** stops dropping or adding.
- Particles follow the depth average: switch back to it (key 0) to drop them.
- **Names:** tracers and spheres are numbered separately in the order dropped: **Tracer 1** (`T1` on the
  map), **Sphere 1** (`S1`). The shared chain is **A1**, **A2**, …; a particle's own is named after it,
  such as **A-S1.1**. Numbers restart after removing all particles.
- **Reset to start positions** (on **On map**) puts every tracer and sphere back where it was dropped,
  clears the tracks and shows the time of the first drop, paused. Press **Play** to run them again, for
  instance after changing a speed, a thrust or a chain. Particles dropped later appear again at their
  own times. Not available while recording.
- **Removing:** select a particle on **On map** (or click its marker) and press **Remove**; the others
  keep their names and colours. Its own chain goes with it. **C** removes all particles.

![A tracer and a sphere with their tracks, a chain of three attractors and the data table](images/particles.jpg)

*A tracer (T1) and a sphere (S1), 90 minutes after release, working through the chain A1, A2, A3, with
the data table at the left.*
### Drifting

A tracer follows the depth-averaged current from the time shown, with a time step of 1–120 s (default
10 s). A grey marker means aground.

- RK4, velocity linear in space and between the records (a record stands for the middle of its
  interval).
- At a shoreline it slides along the edge. It is aground while its triangle is dry by the model's
  own rule (highest corner water level above highest corner ground at most 0.5 m).
- It is a passive tracer: no wind, waves, turbulence or object size. A real floating object will differ.
- A new time step applies from now on; scrubbing back replays the stored track.
- **What is kept:** every step is computed, but a position is stored only once a minute of model time
  (and where the particle has got to). Between stored positions the marker, track and distance are
  interpolated, and the table's speeds and forces are those at the next one. A track is drawn as straight
  pieces a minute long, up to a few hundred metres in a strong current. Steps longer than a minute are
  all kept. Changing something at a time between two stored positions carries on from the interpolated
  place.
- **Many particles** are computed in parallel, since they do not affect one another; the result is the
  same as one at a time.
- Tracks stop at the end of the file. Open boundaries are treated like shorelines.

**When particles move:** only while playing, while recording, and on a forward step (← →, or the
±10 min buttons).

**Picking a time on a plot** (time-series window) changes the flow, not the particles. Each stays where
it is and carries on from there through the flow of the time picked, still playing if it was playing,
or when you next press play. Its elapsed time, distance and track carry on without a break; the clock
and the map show the date of the flow.

**The time slider** instead pauses and moves through the particles' history: back shows where they
were, and forward past what has been computed leaves them where they had got to, with a note on the
map, until you press play.

**Turbine wakes move particles** (Particles window, on to start with) makes tracers and spheres feel
the turbines in the Turbines window: the wake behind each rotor, the water slowed and turned aside ahead of
it, and the rotors' effect on one another, from the same flow model as the map. Each record's farm is
worked out from the water of that record, so the wakes turn and weaken with the tide, and a particle
feels the two records either side of its time in proportion. The wake settings are the Wakes tab's; the
slowing ahead is always included. Each wake is followed 40 rotor diameters, fading out over the last
eight, whatever length is drawn on the map. With turbines in the flow the particles are worked forward
about 25 ms at a time, so the window keeps responding; playback waits for them, and where they go is
the same however the work is cut up. Three things to know:

- The farm is evaluated at the **height of the hubs**, whichever layer the model's velocity is from, and
  only the horizontal part is used. Whether a particle at that layer would be carried so is not known.
- It needs turbines placed along a line in the Turbines window, as the wakes do. Changing a turbine, a wake
  setting or the line starts the particles again from the time shown. A rotor in slack water, stopped, or
  with no wake model has no effect. With it off, the flow is the model's alone, as before.
- A **sphere** feels the turbines through its drag alone, toward the slowed and turned water. The push of
  the water's acceleration is still the model's: a wake's slowing is not a pressure gradient, and taken
  as one it would hold a light sphere at a rotor. So the pressure about a rotor does not act on spheres.

Method and error measurements: docs/particle-tracking.md; the turbine
wakes in docs/particle-wake-flow.md.

### Tracks

- Newer parts of tracks are always drawn over older ones, including where different tracks cross.
  Markers sit on top of all tracks.
- **Tracks fade after** (on **On map**; default 6 h of model time, `--fade`): tracks thin out with age
  and nothing older than this is shown. 0 ("never") keeps whole tracks.
- Fading only changes what is drawn: positions, distance travelled and the readouts are unaffected, and
  raising the fade time brings the older track back.

### Data table

One column per particle and one row per quantity; rows and column widths stay put, only the numbers
change. A dash means the quantity does not apply or is not yet known. **Drag** the table to move it;
**D** (or **Data table** on **On map**) hides it. It appears in recordings.

| Row | Meaning |
|---|---|
| type / diameter | tracer, or the sphere's diameter |
| status | moving, released (no step yet), arrived, aground, routing or no route |
| time, distance | since release |
| speed over ground / in water | relative to the map / to the water around it (a tracer's is its own speed to the attractor) |
| water speed | the current where the particle is |
| attractor in chain | which one it is working toward, of how many |
| to attractor; gain / loss | route distance left; speed of closing (+, green) or falling away (−, red) |
| thrust, drag | spheres only |
| mass + added | the sphere's mass and the water that moves with it |
| momentum; with added water | mass × speed over ground; plus added mass × speed in water, as vectors |

As many columns as fit are shown (at most 8); the particle selected always has one.

## Spheres: motion from fluid forces

On the **Drop** tab choose **Sphere**, set the diameter (default 0.5 m) and density (default
1025 kg/m³, neutrally buoyant), then press **Drop spheres** and click the water. Spheres have a dot in
their marker and sit alongside tracers, so the two can be compared.

- Drag, the water's acceleration (pressure gradient and added mass), Coriolis and the sphere's own force
  decide its motion. It is treated as fully submerged, moving horizontally in the depth-averaged current.
- **Sphere force step** (under Advanced; 0.1–120 s, default 5 s) is the time between calculations of the
  forces.
- Toward an attractor a sphere applies a **thrust** in newtons (the window shows the speed it gives in
  still water). It uses the same routes as a tracer, then brakes and holds position on arrival if the
  force can beat the current.
- At a steady speed drag equals thrust. If the water opposes it faster than its speed through the water,
  the sphere is carried backwards: raise the force.
- It is aground where the water is shallower than its diameter.
- Without a force of its own, a neutrally buoyant sphere moves almost exactly like a tracer.

```powershell
fvcom --time 1800 --drop=-64.45,45.312 --sphere 0.5 --attract=-64.43,45.368 --force 100 --advance 180
```

Equations and limits: docs/particle-tracking.md.

### Animals as spheres

On the **Drop** tab of a sphere, **Animal** makes the next sphere stand for a fish or marine mammal. Its diameter and
density are set so that it weighs what the whole animal does, and its thrust so that in still water it moves at the
animal's **Sustained** or **Burst** swimming speed. A sphere is far blunter than a fish, so the thrust is more than
the animal itself makes; the mark beside the swimming speed gives the animal's own. **Where these figures come from** says for each whether it was
measured on the species, taken from a relative, or estimated; many are estimates. **Pictures of the animals on the
map** shows them in place of plain markers. Sources: docs/particle-species.md.

## Attractor chains

An attractor is a point particles work toward. Add several and they form a **chain**, worked through in
the order added. A tracer gets a velocity of its own, 0–5 m/s, **added** to the current; a sphere
applies a thrust.

<img src="images/attractor-chain-window.jpg" width="340" alt="The Particles window on its Attractor chain tab, listing A1 to A3">
**Building a chain:** on the **Attractor chain** tab choose **All particles** or one particle, press
**T** (or **Add attractors to chain**) and click the water for each attractor in turn; press T or Esc to
finish. The tab shows the order, such as A1 → A2 → A3. Clicking a particle's marker while adding
switches to that particle's own chain. **X** removes the last attractor, **×** any one, **Clear chain**
all.

- **Shared or own:** the chain for **All particles** is shared, and each particle progresses along it
  separately. Give one particle a chain of its own and it works through that instead; clear it and it
  rejoins the shared chain.
- **Circle:** a radius around an attractor. Entering it counts as reaching it, and the particle turns to
  the next. Set **Circle for new ones** before adding, or change each one in the list. "none" means
  within 20 m (also the smallest that applies). The circle is drawn on the map.
- A particle does not slow down or brake for an attractor on the way. At the **last** one it continues
  to the centre and holds there, as far as its speed or thrust allows; it does not repeat the chain.
- Reaching is judged along the whole path of each step, so a long step cannot jump over a circle. The
  circle is a straight-line distance: a wide one can reach across a headland or sandbar.
- Particles head straight for the attractor when the line is clear, otherwise round the land by the
  shortest route (dashed line). Fainter dashes join the chain's attractors.
- **Route depth** (under Advanced; default 8 m below mean sea level): routes keep to water at least this
  deep, because the shortest line round a headland crosses flats that dry. Where there is no deep-enough
  way any water is used, and a particle may run aground.
- The route is the shortest by distance. It does not use or avoid the current, so a particle slower than
  the current can be carried away and take much longer, or never arrive.
- Changes apply from the time shown. Removing an attractor keeps particles working toward the same later
  one; moving a particle between the shared chain and its own starts from the first.
- Routes are worked out in the background, about 3 s per attractor; particles wait for them.

From the command line, repeat `--attract` for the shared chain (a third number is that attractor's
circle, m):

```powershell
fvcom --time 1800 --drop=-64.40,45.355 --sphere 0.5 --force 120 --attract=-64.43,45.365,300 --attract=-64.40,45.345 --attract=-64.37,45.36 --advance 90
```

## Particle layouts

A **layout** is an arrangement you can drop again: where each tracer and sphere starts, what it is
(size, density, speed or thrust), the attractor chains and the calculation settings under Advanced.
Where particles have got to is not part of it. Use the **Layouts** tab of the Particles window.

<img src="images/layouts-window.jpg" width="353" alt="The Layouts tab with two saved layouts">

- **Save:** type a name and press **Save** (or Enter). A name already used shows **Replace**.
- **Load:** one click on a saved layout drops it at the **time shown**, from the places the particles
  were first dropped. So the same release can be repeated at different states of the tide, or on
  another file covering the same water.
- With something already on the map there are two buttons. **Replace** removes it first. **Add** keeps
  it: the added particles work along the layout's own chain, and the settings stay as they are.
- **×** deletes a saved layout, after asking.
- **Open file…** and **Save to file…** read and write layouts anywhere, to keep or share them.
- Anything not on water in the file that is open is left out, and the message says how much.

Saved layouts are JSON files in `%LOCALAPPDATA%\fvcom\layouts`. They can be written or edited by hand;
values out of range or misspelt names are refused, with the reason:

```json
{
  "fvcom_layout": 1,
  "tracer_step_s": 10,
  "force_step_s": 5,
  "route_depth_m": 8,
  "chain": [
    { "lon": -64.43, "lat": 45.365, "circle_m": 300 },
    { "lon": -64.40, "lat": 45.345 }
  ],
  "particles": [
    { "type": "tracer", "lon": -64.40, "lat": 45.355, "speed_m_s": 1.0 },
    { "type": "sphere", "lon": -64.40, "lat": 45.345, "diameter_m": 0.5, "thrust_n": 120 }
  ]
}
```

Only `fvcom_layout` is required, and for a particle its `type` and position (a sphere also needs
`diameter_m`). `chain` is shared by all particles; a particle may have a `chain` of its own.

From the command line, `--layout` takes a saved name or a file:

```powershell
fvcom --time 1800 --layout "Minas pair" --advance 90
```

## Saving tracks

**Save tracks…**, near the bottom of the Particles window on every tab, writes where the tracers and
spheres have been. Choose how often to give a position: 1 min (default), 10 min or 1 h. The first and
last positions are always included.

| File | Contents |
|---|---|
| `.csv` | a line for every position, particle after particle |
| `.geojson` | WGS 84, a line for each particle (opens in QGIS), with the positions' times in its properties |

CSV columns: `particle`, `type`, `time_utc`, `elapsed_s` since release, `lon`, `lat`, `distance_m`,
`state` (afloat or aground), `speed_over_ground`, `toward_deg`, `water_speed`, `speed_through_water`
(m/s), `diameter_m`, `density_kg_m3`, `drag_n`, `thrust_n`, and `attractor` (which of its chain it is
heading for). A figure that does not apply is blank, as are the motion figures at the release.

- Everything kept is written, from each release to the furthest it has been run, whatever time the
  map shows and however far the drawn track has faded. If particles are still catching up, the message
  says so.
- **Remove all** and **Reset to start positions** discard the tracks, so save first.
- Times are the particles' own. If you picked a time on a plot (which changes the flow under them
  without moving their clocks), the file carries a note.

```powershell
fvcom --drop=-64.40,45.355 --advance 360 --screenshot map.png --tracks tracks.csv
```

## Moorings

The **Mooring** button (or **O**) opens a window that moors things at spots you choose and shows how
each sits in the model's current. Like the other windows it can be dragged, resized and collapsed. The lines are simulated with [MoorDyn](https://moordyn.readthedocs.io),
a lumped-mass mooring model, whose source is included in `moordyn/`.

![The Moorings panel with a surface buoy: the list of moorings, its position and settings, and a side view of the line in the current](images/mooring.jpg)

*A surface buoy at the FORCE site: side view along the current. The loads are listed below it.*

1. Pick a layout under **Start from**.
2. Press **Place on map** and click the water, or [type the position](#positions).
3. Change it under **Anchors and lines**, **Junction**, the line, float or buoy, and current profile.

Rest the mouse on a setting (its name or its box) for a second to see what it means, its units and,
where it is one of MoorDyn's inputs, MoorDyn's name for it.

Every mooring is made the same way: **1 to 8 anchors**, each with a line; optionally a **junction** where
those lines meet, with one line from it up; and a **float below the surface** or a **buoy on it** at the
top. The layouts under **Start from** only fill that in, and can be changed into one another. Choosing
one lays the mooring out afresh, keeping its position, station, release and current profile.

| Start from | Is | Starting figures |
|---|---|---|
| Subsurface float | one anchor, one taut line, a float | 10 m of 16 mm wire-core wire rope; float lifting 1.8 kN |
| Float with instrument | one anchor, an instrument as the junction, a float | 5 m below the instrument and 5 m above |
| Three-leg subsurface float | three anchors to a float | anchors 20 m out, float 10 m up |
| Surface buoy | one anchor, one slack line, a buoy | 1.2 m across, 400 kg, 80 m of 16 mm studless chain |
| Four anchors to a float | four anchors to a float | anchors 20 m out, float 10 m up |
| Bridle to a surface buoy | three anchors to a junction float, one line to a buoy | anchors 30 m out, junction 8 m up, 70 m up to a buoy 2 m across (fitted to the depth if known) |

The figures are only somewhere to start: enter your own.

### Anchors and junctions

Under **Anchors and lines**, choose what the lines are **Holding**:

- **Float below the surface**, at a **Float height** above the bed (not asked where the lengths already
  say it). A line length of 0 is *taut*: the straight distance to the float, or to the junction.
- **Buoy on the surface**. Without a junction the lines are made fast to its bottom and each needs a
  length; one anchor's line must be at least 1.1 times the depth.

Place each anchor by typing its latitude and longitude, dragging its mark on the map, or pressing 📍
and clicking. A single anchor at the mooring's position moves with the mooring's own mark. **Add anchor**
puts one in the widest gap, **Add on map** adds one at each click (Esc stops), ✖ removes one, and
**Spread** lays a number of them evenly at a radius from a first bearing. **Fit lengths** makes lines to a
float or junction taut, and a line to a buoy 1.15 times the straight distance in the water shown.
📌 fixes an anchor: it cannot be dragged, retyped or removed, and stays at that place on the ground when
the mooring is moved (Spread waits until none is fixed). Fixed anchors are drawn square.
Anchors are kept relative to the mooring's position, so moving the mooring carries them all.

Under **Junction**, tick **Anchor lines meet below the top, with one line up**:

- **Junction height** above the bed, which sets the length of taut anchor lines. With a single anchor line
  of a given length, that length says it.
- **Line up**, its length to the float or buoy (0 is taut, under a float), and optionally its own material.
- **What is at the junction**: mass, volume and drag area, which may be a float, a weight, a bare
  connector (all zero) or an instrument.

Where the junction comes to rest is calculated, and listed with the loads. The seabed is taken flat, at
the depth at the mooring's position, under every anchor. A line too short to reach is named and the
mooring refused.

Moorings saved by earlier versions, as one of five types, load as the same mooring in this form and
give the same figures. Files saved now do not open in earlier versions.

### Directions of mooring loads

Wherever loads are reported (the Moorings window's figures and run graphs, the floating-turbine
results and the run CSV), directions are given in nautical terms and can be referenced two ways,
chosen with **Directions from** above the report:

- **True north**: true bearings, `045°T`, clockwise from true north, toward which the thing lies or
  the line pulls.
- **Set of the current**: relative bearings clockwise from *down-set* (the way the current flows
  toward), as a relative bearing is from a ship's head: 000° down-set, 090° abeam to starboard
  (stbd), 180° up-set, 270° abeam to port. At slack water (under 0.05 m/s) there is no set and true
  bearings are given.

Anchor loads carry the bearing the line pulls the anchor toward. The run CSV gives set, drift,
and every bearing both true and relative to the set (`..._deg_true`, `..._deg_rel_set`, -180 to 180,
positive to starboard).

The Moorings window and the floating-turbine results show the side view and the top-down view side by
side. Drag inside a view to move it, use the wheel to zoom about the pointer, and double-click to put it
back; drag the divider between them to change their widths and the strip under them to change their
height. The top-down view shows the current as streamlines and the pull of the line on each anchor as
a vector (one length scale, labelled with its size and bearing in the reference chosen). Nothing
on the page moves while MoorDyn works: its progress is shown without taking room.

### Several moorings

The moorings are listed at the top of the panel. Pick one there, or click its mark on the map, to see and
change it; everything below the list belongs to that one. Each is worked out for the time shown and drawn
on the map, the selected one in orange.

| To | Do |
|---|---|
| add one | **Add mooring**, then click the water. It starts as a copy of the selected one |
| move one | drag its anchor or top mark on the map; or **Move on map** and click; or type a position |
| remove one | **Remove** beside it in the list |
| remove them all | **Remove all** |

There is no undo, so save what you want to keep first. Moorings are not kept when `fvcom` closes. They
stay when you load other model data, and one outside that mesh says so. They do not affect one another
or the water.

### Positions

**Anchor latitude** and **Anchor longitude** show where the selected mooring is (its anchor, or, under
**Mooring position**, the point its anchors are laid out about). Type new ones and press **Enter** or
**Set position**. Accepted forms:

| Form | Example |
|---|---|
| decimal degrees | `45.3655 N`, `64.4225 W`, or `-64.4225` |
| degrees and minutes | `45 21.93 N` |
| degrees, minutes, seconds | `45°21'55.8"N` |

A longitude with no `W` or minus sign is east. A position off the model mesh is refused.

### Saving and loading

Moorings are saved and loaded with everything else from the **File** menu: **Save assets…** ticks the moorings that
are placed on the map (with their positions and settings), and **Load assets…** adds those in a saved file, or
replaces those there. A mooring file saved by an earlier version, one mooring or several, opens there too; the
ones that come with the app are in the `moorings` folder of the source. **Remove all** clears the list.

### Choosing the line

In the **Line** section (**Anchor lines** where there is a junction) pick a **Material** and a size from 6 to 150 mm: the **bar diameter** of a chain,
or the **rope diameter** of a wire or rope, as they are sold. The five figures MoorDyn uses follow from
the two and are shown below; change any of them by hand (to a maker's data, say) and the material reads
**Custom**. The anchor lines are all of one make; the line up from a junction may be of another. Materials: studless chain, stud-link chain,
6-strand wire rope with a wire or fibre core, polyester rope, nylon rope.

### Motor on a surface buoy

A surface buoy can be given a motor: **Motor** in the panel sets its **thrust** (N, up to 50 000) and
the compass bearing it pushes **toward**. Each record is then solved with the motor running, giving
where the buoy holds, its tilt, the line's shape and tension and the anchor loads. It is saved with the
mooring and noted in the CSV of a run. A file with a motor set does not open in older versions.

- The thrust is **constant and level**, whatever the buoy's tilt or the water's speed past it, and its
  bearing does not turn with the tide. A real propeller usually gives less in water already flowing its
  way.
- It acts at the **bottom of the buoy**, where the line is also attached.
- As everywhere here, only the state of rest is given: not how the buoy gets there, swings or oscillates.
- MoorDyn has no such input. fvcom adds it to the bundled copy
  (what was changed).

**Check the heel**, with or without a motor. The panel gives the buoy's angle from upright and warns
beyond 20°. MoorDyn's buoyancy on a tilted cylinder does not add up, leaving a sideways force that is
not there. It was checked in still water, where the anchor must hold the thrust:

| Buoy | Anchor's sideways load against the thrust |
|---|---|
| level (under 2°) | within 6 %, 2 % on average (129 cases) |
| heeled over 50° | up to 90 % low, 11 % out on average (32 cases) |

Angles between did not occur in those trials, so their accuracy is **not known**, and 20° is a
cautious choice. The starting buoy (1.2 m across, 2 m tall, its mass spread evenly) is easily heeled:

- With a motor in 41 m of still water it lay over by 64 to 71° at 500 to 1500 N, and the anchor load
  was 20 to 55 % low.
- Without a motor, 14 of 24 hourly records of a day at the FORCE site passed 20°.

A buoy 2 m across and 1 m tall of the same mass stayed level in the motor trials, and did not pass 20°
over that day.

Side view and arrows are drawn in the upright plane through the anchor and the buoy when there is a
motor, with the part of the current lying in it.

### Coarseness of the lines

A line is simulated as a chain of straight segments. **Segment length**, under the figures in the
**Line** section, sets the longest a segment may be (0.2 to 100 m, each line cut into 1 to 100). Left at
**automatic** a line has 5 to 30 segments of about 2 m (3 m under a buoy or with several anchors). Below
it the panel shows what this comes to, and the time step that goes with it.

Longer segments solve faster. One solve in 41 m of water with a 3 m/s current and the starting figures:

| Type | Segments automatic | Segment length 5 m |
|---|---|---|
| Subsurface float (10 m line) | 90 ms, 6.126 m off anchor, 1992 N | 34 ms, 6.147 m, 1977 N |
| Float with instrument (5 m + 5 m) | 260 ms, 6.691 m, 2123 N | 31 ms, 6.709 m, 2114 N |
| Three-leg (22 m legs) | 110 ms, 0.148 m, 6247 N | 120 ms, 0.147 m, 6255 N |

These are taut lines, which a few segments describe well. Check a coarse line against a finer one before
relying on it, above all a slack line with part on the seabed. The setting is saved with the mooring.

**At the time shown**: a side view in the upright plane along the current (same scale both ways), then
the float's or buoy's distance from the anchor, its height, the water over it or the buoy's freeboard,
the greatest tension and each anchor's sideways and lifting loads. The map shows the anchors and the
line from above; at most mooring sizes that is only a few points across.

**Through time**: **Run whole file** solves the selected mooring for records 10, 30, 60 or 180 minutes apart and
plots current, distance from the anchor, tension and anchor load; click a plot to show that time on the
map. **Save CSV…** writes every figure, including a surface buoy's heel (`buoy_heel_deg`).

### How long it takes

Each record of each mooring is one thread's work: MoorDyn is not parallel, and a mooring is too small to
share out. So `fvcom` spreads moorings and records over the cores instead, keeping two for the window.
The moorings on screen and **Run whole file** have a pool of threads each, so the screen does not wait
behind a run. A run started while another is going waits its turn.

In a run, a float held from **several anchors** is carried on from each record to the next rather than started again
from still water, in stretches of up to 24 records (a sixteenth of the run if that is shorter). In trials
this agreed with solving each record afresh to within 1 mm and 0.4 % of the tension, and took about half
the solving time on one thread. For the subsurface float it saved nothing and for the float with
instrument about a tenth, so they are solved afresh; a surface buoy cannot be carried on, because its
anchor depth changes with the tide.

Measured 2026-11-30 on an Intel Core Ultra 5 225H (14 threads) with the starting figures, 41 m of water
and a made-up tide of up to 3 m/s:

| Type | One record | 288 records |
|---|---|---|
| Subsurface float | 0.07 s | 3 s |
| Three-leg subsurface float | 0.1 s | 4 s |
| Float with instrument | 0.25 s | 11 s |
| Surface buoy | 1 s | 35 s |

Times rise with finer, stiffer line (the time step must be shorter) and with slack line and buoys that
take long to come to rest. A run also streams the cell's series first (see [Speed](#speed-and-responsiveness)).
A run keeps only a few figures for each record, and its plots are drawn from those without copying them.
To repeat the measurement:

```powershell
cargo test --release --manifest-path fvcom/Cargo.toml mooring_timing -- --ignored --nocapture
```

### Where the figures come from

**These are first estimates, not product data.** Real lines differ between makers and constructions:
use the supplier's figures where you have them.

With *d* the nominal diameter **in mm**:

| Material | Mass in air, kg/m | Stiffness EA, kN | Volume-equivalent diameter | Cd on *d*: across, along |
|---|---|---|---|---|
| Studless chain | 0.0199 *d*² | 85.4 *d*² | 1.80 *d* | 2.4, 1.15 |
| Stud-link chain | 0.0219 *d*² | 100.5 *d*² | 1.89 *d* | 2.6, 1.4 |
| Wire rope, wire core | 0.0039897 *d*² | 40.4 *d*² | 0.81 *d* | 1.8, see below |
| Wire rope, fibre core | 0.0036109 *d*² | 36.7 *d*² | 0.77 *d* | 1.8, see below |
| Polyester rope | 0.0007978 *d*² | 1.09 *d*² | 0.86 *d* | 1.6, see below |
| Nylon rope | 0.0006476 *d*² | 0.118 *d*² | 0.85 *d* | 1.6, see below |

- **Mass and stiffness** are those of the OrcaFlex line type wizard: chain from a chain maker's
  catalogue (stiffness from its modulus on the two bars of a link) [1]; rope and wire mass [3]; rope and
  wire stiffness [4]. The ropes are 6×19 wire and 8-strand fibre [2]. The fibre-rope stiffness is for
  worked, wet rope under slowly changing load; it is about twice as stiff under wave loading [4].
- **Drag coefficients** are DNV-OS-E301's, on the nominal diameter [5], [6]. Its "stranded rope" value is
  used for the wire ropes and "fibre rope" for polyester and nylon. The edition cited is from 2010 and
  has since been replaced: check the current one for design work.
- **Drag along a rope or wire**: DNV says it can often be neglected and gives no value. `fvcom` puts in a
  small coefficient of 0.05 of its own.
- **Volume-equivalent diameter** (what MoorDyn means by diameter [7]) is worked out from the mass and the
  density of the material: steel 7800 kg/m³ [1], polyester 1380 [8], nylon 1140 [9]. MoorDyn takes drag
  on this diameter, so each coefficient is rescaled to give the same force as DNV's on *d*.
- Figures are rounded to six significant digits.

Other numbers the model uses, which are **`fvcom`'s own choices with no outside source**:

| What | Value |
|---|---|
| Float, instrument and buoy starting masses and sizes; line lengths and layout | as in the panel: placeholders |
| Added mass coefficient: lines across / along, points, buoy across / ends | 1.0 / 0.0, 0.5, 1.0 / 0.6 |
| Buoy drag coefficient, across and ends | 1.0, 1.0 |
| Line internal damping | 80 % of critical (`BA/-zeta` = −0.8) [7] |
| Current profile | power law, exponent *n* = 7 |
| Bed roughness length *z0*, if the log law is chosen | 3 mm |

Water density 1025 kg/m³, gravity 9.80665 m/s², and seabed stiffness 3×10⁶ Pa/m and damping
3×10⁵ Pa·s/m are the same as MoorDyn's usual values [7]. The one-seventh profile is a common
approximation, not a fit to this site: a study of Minas Passage current-meter records found other
profile shapes fit better [10].

**References**

1. Orcina, OrcaFlex help, [Chain: Mechanical properties](https://www.orcina.com/webhelp/OrcaFlex/Content/html/Chain,Mechanicalproperties.htm)
2. Orcina, OrcaFlex help, [Rope/wire](https://www.orcina.com/webhelp/OrcaFlex/Content/html/Ropewire.htm)
3. Orcina, OrcaFlex help, [Rope/wire: Mass per unit length](https://www.orcina.com/webhelp/OrcaFlex/Content/html/Ropewire,Massperunitlength.htm)
4. Orcina, OrcaFlex help, [Rope/wire: Axial and bending stiffness](https://www.orcina.com/webhelp/OrcaFlex/Content/html/Ropewire,Axialandbendingstiffness.htm)
5. Det Norske Veritas, [DNV-OS-E301 Position Mooring, October 2010](https://rules.dnv.com/docs/pdf/dnvpm/codes/docs/2010-10/OS-E301.pdf), Ch. 2 Sec. 1, B701
6. Orcina, OrcaFlex help, [Chain: Drag](https://www.orcina.com/webhelp/OrcaFlex/Content/html/Chain,Drag.htm)
7. MoorDyn documentation, [Input Files](https://moordyn.readthedocs.io/en/latest/inputs.html)
8. Wikipedia, [Polyethylene terephthalate](https://en.wikipedia.org/wiki/Polyethylene_terephthalate) (density 1.38 g/cm³)
9. Wikipedia, [Nylon 66](https://en.wikipedia.org/wiki/Nylon_66) (density 1.14 g/cm³)
10. Enders, L. and Karsten, R. (2023), [Improved Modelling of Vertical Velocity Profiles at a Tidal Energy Site](https://doi.org/10.36688/ewtec-2023-563), EWTEC 2023

### What is assumed

- **Each record is a state of rest.** The current is held and the mooring run until it stops moving,
  with the water surface where the tide has it. So there is no motion from one record to the next, and
  no waves, turbulence, vortex shedding, release or line-break events. (A run of several anchors to a float starts each
  solve from the last for speed; the answer is still the state of rest.)
- **The current** is the depth average of the model cell under the mooring, the same everywhere
  horizontally. How it varies with height is chosen for each mooring under **Current profile**:
  - **Power law** (the default): `(n+1)/n · (z/H)^(1/n)` times the depth average; n = 7, or 0 for uniform.
  - **Log law** (law of the wall): `ln(z/z0) / (ln(H/z0) − 1 + z0/H)` times the depth average, and no
    flow below the bed's roughness length `z0` (3 mm unless changed).

  Both average over the depth `H` to the model's value. The depth-averaged data give no vertical profile
  to check either against, and drag depends strongly on it.
- **The seabed is flat**, at the model mesh's depth in that cell. A bathymetry survey is not used.
- A subsurface mooring that would reach within 1 m of the surface, or a surface buoy whose line is less
  than 1.1 times the depth, is refused for that record, as is any line too short to reach.
- Floats and instruments are points with mass, volume and drag area; the buoy is an upright cylinder.
- Checked against hand calculations for a float on a taut line and a still buoy's draft; **not**
  against field measurements. Not for design certification.

```powershell
fvcom --mooring float --mooring-at=-64.4225,45.3655 --mooring-run 60
```

## Deployment planning

A window for laying out an operation on the water, **phase by phase**, like a process flow chart: select a phase, add
assets to it, then say in the later phases what became of them. Switch on **Deployment** in the top bar. It is a
feature of its own: it needs no cell chosen, and opening, changing or closing the [time series](#time-series-at-a-cell)
does not affect it. The map is never held: pan, zoom, choose a cell, press **R** and use the other windows while you
plan. Closing the window hides the plan's marks on the map and stops it taking clicks and drags; switching
**Deployment** on again brings the plan back as it was. The plan is not saved: copy the run sheet before closing
`fvcom`. It never changes the real moorings, turbines or assets. At the very top of the window is a
[compass](#compass-vectors-and-points) to take bearings from the map, true and magnetic; it belongs to the window, not
to a phase.

Across the top the plan is a **flow chart**: one box for each phase, joined by arrows, scrolling sideways when it is
long. The boxes are all the same size. A box has a heading with the phase's number and, under it, its name if it has
one, then an entry for each change in it, one above the other: the asset's name, and under it what happened to it
(*placed*, *steamed 320 m*, *moved 1.41 km*, *dropped by Kipawo*, or *no new position yet* if it is set to move but
is still where it was). A name that is too long is cut short with "…" and shown whole when the pointer is on it. A
box shows five entries; **+3 more** stands for the rest, and lists them when the pointer is on it. The phase that is
selected has a bright outline and a bar along its top; the others are marked when the pointer is on them. Click
anywhere on a box to select the phase; **+ Add phase** puts a new one at the end, after the last arrow (phases can't
be reordered), and the chart scrolls to show the box that is selected. With no phases the window offers only
**Add phase 1** and says what to do. Below the chart is the selected phase: its name, **Add asset**, and each asset
in it with its change, its position and its controls.

### Phases and assets

**Add asset** offers four groups:

| Group | |
|---|---|
| **Vessels** | the Huntley's Diving and Marine vessels, once each; a row's **Vessel details** open their published size, speed, equipment and source |
| **Equipment** | anchor, clump weight, marker buoy, or **other** with a name you type; added as often as needed and numbered (Anchor 1, Anchor 2). An anchor or clump weight a vessel drops hangs from it on a [chain](#chains-to-anchors-and-clump-weights) |
| **Platforms** | the floats and the FORCE bottom lander, numbered the same way |
| **Loaded in the app** | the moorings loaded (each station's chain link anchor and SUB float), the [turbines and platforms](#turbines) placed, the export cables' ends, and the floating turbines' anchors and [assets](#assets) added by hand; each once |

Nothing loaded in the app is in the plan, or measured from, until you choose it here. A new asset (but not a loaded
one, which comes in at the position the app has) waits for a click on the map to be placed (Esc cancels, leaving it in
the middle of the map where it was put); it can also be placed by typing, as below.

Every asset from the earlier phases is available in the next, at the position it had, marked **carried over**.

### Changing an asset in a phase

In each phase an asset is either carried over or has one change:

| Change | For | Where it is |
|---|---|---|
| **Placed** | any asset, in the phase it is added | a click on the map, typed latitude and longitude, or a range and bearing from the focus; a loaded asset can also take **its position in the app** |
| **Steamed to a new location** | vessels | set the same ways; the row shows the distance, true bearing and time, and the speed (starts at 6 kn, or the vessel's top speed if lower) can be lowered or raised up to the top speed |
| **Moved to a new location** | everything else | set the same ways |
| **Dropped by** | everything but a vessel | no location is asked for: it lands where the chosen vessel is at the end of that phase |

Positions are worked out, not copied. A vessel placed in phase 1 and steamed to a new location in phase 2 can have an
anchor added in phase 3 and **dropped by** it: the anchor lands at the phase 2 location, and **follows it if that
location is changed**. If the vessel steams away in phase 4 the anchor stays where it was dropped. Editing a phase
updates the later ones only where they carry over from it or depend on it.

Positions are typed as decimal degrees (`45.3715`), degrees and minutes (`45 22.29 N`) or degrees, minutes and
seconds (`45°22'17"N`), with west and south negative or marked W and S. Text that can't be read is refused with a
message and changes nothing.

To undo a change in a later phase choose **Carried over** again. **✖** removes an asset from the whole plan, and is
offered in the phase it was added in (its hover text says what goes); removing a vessel leaves what it dropped where it
was (placed there if it was added in that phase, otherwise moved there). **Remove phase** takes out the phase's changes
and the assets added in it, with the same care for what a vessel dropped.

### Marks on the map

The map shows the assets where they are at the end of the selected phase: the vessel and platforms as their pictures
(the vessel at its true size when that can be seen), equipment and loaded assets as marks, an **arrow from the old
position to the new** for each steam or move in the phase, and earlier routes faintly.

Drag a mark to set it in the selected phase: a carried-over vessel becomes steamed, another carried-over asset
becomes moved, and one already changed has its position corrected. A dropped asset can't be dragged: it says that it
follows its vessel. While the window is open the plan's mark is taken hold of first, so a mark lying on top of a real
mooring or turbine moves, and the real one does not. A tool waiting for a click on the map still comes first.

### Compass, vectors and points

The **Compass** button at the top of the window, above the flow chart, waits for a click on the map and drops a
compass there (the button stays pressed while it waits; press it again or Esc to stop). There is one compass:
dropping it again moves it, and the vectors already drawn from it stay where they are. It works with no phase in the
plan and with or without model data. Its picture keeps a size that can be read at every zoom, while its centre stays at
its place on the ground. It is drawn like the compass rose of a nautical chart: an outer **true** ring (ticks every 5°,
numbers every 30°, true north at the top under a star, labelled **True N**) and, inside it, a **magnetic** ring in
magenta turned by the declination (its own numbers and cross, **MAGNETIC** along its north line, and an arrow to
**Mag N** on the true ring). Under it the **variation** is written as a chart gives it (*VAR 16°12′ W (2026)*).
The **mean flood** (blue) and **ebb** (red) directions of the model cell under the compass are arrows across the
rose, with their bearings (true and magnetic) under it and in the window; they come from the whole record of the
file open, as in [Focus, rings and the water](#focus-rings-and-the-water), and appear once the record has arrived.

**Declination.** Magnetic north comes from the World Magnetic Model **WMM2025** (NOAA NCEI and the British Geological
Survey; degree and order 12, valid 2025.0 to 2030.0), at sea level at the compass, for the date of the playback time,
or today's date when there is none; the window says which. The model's coefficients and NOAA's test values are in
`assets/magnetic/` (with where they came from), and the tests hold the result to NOAA's published values to 0.01°. Type a
declination instead (east positive, -180° to 180°) with **Type a value**, and go back with **Use WMM2025**. Outside the
model's dates the window says so and asks for a typed value; with no declination the compass shows true north only
and bearings are true. A magnetic bearing is the true bearing minus the declination, from 0° to 360°.

**Vectors.** The compass's centre lights up under the pointer. **Right-click the centre** to start a vector: an arrow
follows the pointer, labelled live with its true and magnetic bearings and its length, until a **left click** sets its
end. Draw as many as you like from the centre; a vector under 1 m is not placed. Placed vectors keep their arrowhead and
a label with both bearings and the length. A vector lights up along its whole length under the pointer (about 8 points
either side of the line count).

**Points.** **Left-click a vector** to mark the nearest place on the line to the click. The map and the window give the
point's latitude and longitude to six decimals and its distance from the vector's start; a double click leaves one
point (and does not zoom).

**Copies.** **Right-click a vector** to make another of the same length and direction. It follows the pointer by its
start and is placed with a left click anywhere on the map (the compass's centre included), always parallel to the arrow
it was made from. A copy takes its length and true bearing from the vector it came from, so a copy of a copy of a copy
is the same as the first. Copies are vectors like any other: they light up, take points and can be copied.

While something is being placed the map shows a prompt, the pointer is a crosshair and right clicks do nothing; Esc stops
what is being placed and leaves the rest. A click the compass uses is not the map's: no tracer is dropped, no cell is
opened and there is no zoom. Another tool waiting for a click comes first, and starting the compass cancels an asset
waiting to be placed and the other way round. Dragging still pans (or moves a plan asset).

The **Compass** section of the window lists the vectors with their points, each with **Remove** (removing a vector
removes its points but not its copies), **Copy positions** (the compass, the vectors' starts and ends and the points as
CSV) and **Clear compass** (everything). It is closed while there is nothing in it. Closing the Deployment window hides
the compass and stops it taking clicks; opening it again brings it back, and opening another model file leaves it
alone. The compass is not saved and is not in the run sheet.

### Chains to anchors and clump weights

An **anchor** or **clump weight** (chosen from the picker as such) that a vessel **drops** hangs from that vessel on a
chain. In the phase it is dropped and in every later phase that carries it over, its row has a **Chain** section; the
section goes when the asset is moved, placed, or its vessel is removed, and dropping it from another vessel starts a
chain to that one. Marker buoys, equipment added by name, platforms and assets loaded in the app have none.

The chain is one [MoorDyn](#moorings) line between two fixed ends: the asset on the seabed, and a point on the surface at the vessel,
both where they are at the end of the selected phase (the vessel having steamed or not). It is run in the model's water
at the asset until it stops moving: the seabed is the model depth plus the surface elevation, the current is the model's
depth-averaged current shaped by the Moorings window's usual current profile, and the record used is the one at the
**time shown in the viewer** (the plan has no times of its own). It needs a model file; without one, or where the model
has no water at the asset, the section says so. It is worked out off the window's thread, for the phase on show only,
and again when the positions, the water or the options change; while it catches up the picture is dimmed and marked
as being updated. Nothing in the plan moves because of it: the chain's pull is only reported.

The options are its **length** (starting at three times the water depth where it was dropped, to the nearest metre),
its **type** (studless or stud-link) and **bar diameter** (starting at studless, 16 mm), and, under **Chain figures**
(closed to begin with), the equivalent diameter, mass in air, stiffness EA and the drag across and along the chain that
MoorDyn uses; type and bar diameter set the figures and the figures can be changed by hand, as in the Moorings window.
The options belong to the asset and are the same in every phase.

The picture is the chain from the side, in the upright plane through the asset and the vessel (along the current when
the vessel is straight above), to one scale both ways, with the seabed, the surface and the depth, the asset, the
vessel and a scale bar. Beside it are the **horizontal distance**, the **chain on the seabed**, the **tension at the
vessel**, and the sideways and upward **pull on the asset**. Straight under the vessel the chain is slack and the
slack lies on the seabed. If the chain is shorter than the straight way between its ends it is not run: the section
says it can't reach and the shortest length that would. MoorDyn failing, or not settling, is said plainly.

Held at both ends, the chain is a still-water-style picture of one line: no waves, no motion of the vessel (it does
not heave, drift on the chain or snatch), no holding capacity of the anchor, and one chain to one vessel.

### Focus, rings and the water

**Range rings and bearings** are drawn round the **focus**, with the pointer's range and bearing from it, however the
map is panned and zoomed. The focus is an asset in the plan, at its position in the selected phase: the first asset
added to begin with, then the one chosen in **Focus** (in the window and in the top bar) or with **⌖** on a row. If the
chosen one is not in the selected phase the first asset that is is used, and with none nothing is measured. Ranges are
metres over the ground and bearings are true (from north). **Plan around it** on an asset of the [Assets](#assets)
window adds that asset to the selected phase, at its position in the app, if it is not in the plan, and makes it the
focus (it is off until a phase is selected).

The **depth** at the focus and the directions the tide **floods** and **ebbs** come from the model cell it is in, which
the plan streams for itself, as the time series does; they appear once a model file is open and its record has
arrived, and the cell is not opened again at every step of a drag. **Bring the focus into view** centres the map on it,
and **250 m**, **500 m** and **1 km** zoom to a square of that much ground round it.

### Run sheet

**Copy run sheet** puts the plan on the clipboard as text: each phase and what changes in it, with coordinates,
distances, true bearings and steaming times. Times assume **still water**: no current or leeway is applied.

## Turbines window

**Turbines** opens a window (its first tab, **Line and section**) for assessing a site, being built in stages. So far:

1. **Draw a line on the map**, the large button at the top, then click the two ends, A and B (Esc stops). Each line is a [group of turbines](#turbine-groups); draw as many as are wanted.
2. **Section** shows the seabed under the line, the water now, and the band the surface moves in over the
   whole file. The seabed is the loaded survey's (**Plot Data › Seabed**) where it reaches and its datum
   is known, and the model mesh's elsewhere; the window says how much of each.
3. **Tidal height along the line** shows the level now and the highest and lowest in the file, on a scale
   of their own. The highest and lowest are read at up to 21 places and interpolated between them.

4. **Through the section** chooses what is shown going through the line: **None** (the seabed and the water
   alone), **Velocity** or **Power density**.
5. **Velocity** colours the water by the velocity through the line, positive toward the right of someone
   going from A to B, and plots its depth average along the line, with the discharge. Each point takes the model's depth-averaged velocity from the nearest element centre (of its
   own element and those touching it); how that varies with height is the **Flow profile** chosen, the 1/7
   power law or the law of the wall (`z0` 3 mm unless changed). With a survey seabed the same velocity is
   applied over the survey's depths, so the discharge with the model's own seabed is given beside it.
6. **Power density** gives the kinetic power crossing the line, in total and in each direction, with its
   mean and highest value per square metre. The water is coloured by it and its mean over the depth is
   plotted along the line, both through the section and in the flow's own direction.

### Turbine groups

Each line drawn is a **group** of turbines, and there can be as many as are wanted. The first line draws as before; once a
group has a line the large button becomes **Add a line: a new group**, which draws another and keeps the first, and **Redraw
this group's line** replaces the group's own: its turbines and platforms stay where they are on the map, joins and moorings kept, and are measured afresh along and off the new line. Every group has a line, its turbines and platforms
(placed along it), their coefficients and moorings, and its own section, power graphs and wakes.

- **Turbine group** at the top of the window chooses the group the tabs below show and change, and **Rename** names it.
  **Remove group** (on the Line and section tab, with **Clear** for the last one) takes a group away, with its line and
  turbines.
- The map shows every group: its line, named, and its turbines, moorings and wakes. The groups share one run of turbine
  and platform numbers, so `T7` means one turbine whichever group it is in.
- The [Assets window](#assets) lists the turbines of every group (with a **Group** fact for each), and a substation, cable or
  grid connection takes power from any number of groups. **Send a whole group to one asset**, in the Assets window,
  joins every platform and lone turbine of a group to one asset at once, directly or with export cable figures; do it
  for a second group to send both to the same place.
- **Turbine groups shown**, at the top of the Assets window, chooses which groups are looked at in everything downstream:
  only the groups ticked are listed, and only what they make is worked out, in the cables, substations and grid
  connections, the graphs, the money and the power paths. Untick a group to see what the rest do without it, or tick
  one alone to see what it alone makes. Nothing is lost: every group is still saved, and drawn.
- Wake particles, the plan's assets and the [Power Export](#power-export) window take every group.

Groups are saved and loaded with the rest ([Saving and loading assets](#saving-and-loading-assets)): a saved setup holds
each group's name and line, and files saved before groups were are one group. A file loaded alongside what is there joins
the group on the same line, and otherwise comes in as a group of its own, on its own line.

### Power density

The power density is `½ρV³`, with `ρ` = 1025 kg/m³: the kinetic power in the flow through each square
metre facing it, not what a turbine would extract. Through the section it is `½ρV²Vₙ`, `Vₙ` being the part
of the velocity through the line. A mean over the depth takes the cube of the chosen flow profile, not the
cube of the depth average: with the 1/7 power law that is 4.5 % more.

**Plot Data › Variable › Spatial power density** shows it over the whole map instead of the speed, with a
colour scale and contour spacing of its own in kW/m² (0 to 20 to begin with); the section's colours follow
that scale. For the depth average it is the mean over each model cell's water depth, with the **Flow
profile** chosen there or in this window (they are one setting); for a sigma layer it is that of the
layer's own velocity. Arrows still show the current. This is the power density of the record shown, not a
mean over time. `--power-density` starts with it on, and `--pmax` sets the top of the scale.

### Turbines

Click a point in the **Section** plot to pick where a turbine's centre goes, then under **Turbines**
choose **Horizontal axis** (a circle, give its diameter) or **Vertical axis** (a square, give its side
length) and press **Add at the picked point**. The swept area is drawn to the plot's own scales, so it
looks tall where the vertical scale is stretched (**True shape** zooms until the two scales match), and
in outline before it is added.

A turbine is **held from** the **Seabed**, at a height above it, or from the **Surface (floating)**, at a
depth below the water, so that it rises and falls with the tide as on a floating platform. Changing which
leaves it where it is in the record shown. A floating one is given its clearance to the seabed at the
lowest level in the file; one on the seabed its clearance to the surface then.

**The other tabs of the Turbines window** are for the turbines placed on the line (the window is one, and the **Turbines**
button in the top row shuts and reopens it). There are six tabs. **Layout and values** has a **Values** table giving each turbine a row (swept area, place,
clearances, speed, power density and kinetic power), with totals for each platform and for all of them,
and under it the tables that set the layout up: turbines on their own, then each platform with the
turbines on it. **Coefficients** and **Power graphs** are described below, as are [**Wakes**](#wakes) and
[**Mooring**](#floating-turbines) (saving is in the **File** menu: [Saving turbines](#saving-turbines)). The window is as tall as what
it shows, up to the height of the map, and then scrolls. Turbines keep their numbers (T1, T2, …) when
others are removed.
**Duplicate** makes another turbine like one, beside it (further across on a platform), and **Duplicate
platform** a whole platform with its turbines, further along.

**On the map** each turbine has a picture (three blades for a horizontal axis, two uprights for a
vertical) with its rotor's width drawn to scale across the way it faces; a platform is one picture until
the map is zoomed in far enough to tell its turbines apart. They stay on the map with the windows shut.
**Drag** a picture to move a turbine, or a platform and all on it, anywhere; a click opens the Turbines
window. One taken off the line keeps its height above the seabed or depth below the water, and takes the
seabed, level and flow where it now is (the lowest level in the file stays that of the line abreast of
it). It is tied to the line by a dashed mark, shown on the section at its distance along with how far off
it is, and brought near the line it snaps back on. **Off line m** in the tables sets the same.

**In the deployment plan** every platform (P1 platform) and every turbine on its own (T1 turbine) is
offered under **Loaded in the app** in the **Deployment** window's **Add asset** picker (a platform's position is
its axis). Once added to a phase it is the plan's own: it does not follow the turbine if it is moved here, and the
plan never moves the turbine.

**Platforms.** Tick two or more turbines and press **Link ticked turbines into a platform**. They then
share a vertical axis amid them (the diamond on the section, which drags the whole platform), floating if
they all did and otherwise held from the seabed. Their spacing along the line becomes their spacing
**across** the platform; each can also be set **ahead** of the axis and **up** from its reference point,
dragged on the section, taken off again, or others added. **Rotation** is about that axis: **turns with
the flow** faces the platform into the flow at its axis in each record, so it swings round with the tide;
**held to a bearing** keeps the bearing you set. The section shows the turbines projected onto its plane,
narrower the more the platform is turned from it, a view from above shows their true layout with the flow,
and the map shows them. The platform's total swept area, power density and kinetic power are given, and turbines whose
areas run into each other are named. A horizontal axis turbine on a platform held askew of the flow is
given only the part of the flow along its axis; a vertical axis one the whole. Wakes, the platform's own
drag and its pitch, heave or mooring are not modelled. Drag either shape on
the section to move its centre, or type its height or depth and its distance from A; one dragged goes no
nearer what it is held from than half its size.

Each turbine is given its swept area (`πD²/4` or `s²`), its clearance to the seabed and to the surface now
and at the lowest level in the file (shown in orange if it breaks either), and, while wholly under water,
the power-weighted speed over the area (the cube root of the mean speed cubed, with the flow profile
chosen), the **power density** `½ρV³` of that speed (kW/m², with `ρ` = 1025 kg/m³) and the **kinetic
power** in the water through it, the power density times the swept area (kW), which is not what it would
extract. A total's power density is its kinetic power over the swept area it is counted from. These use
the flow and seabed at its centre.

**Facing.** A horizontal axis turbine on its own, like a platform, faces **with flow** or is **held** to a
bearing. Held, only the part of the flow at right angles to its swept area turns it
(`speed × |cos(angle)|`), the same whichever way through, so it is taken to generate on flood and ebb
alike. A vertical axis rotor takes the flow from every side, held or not.

**Power made.** In the **Coefficients** tab each turbine takes a table of **Cp** and **Ct**
against **tip speed ratio** (typed row by row, or pasted as lines of `TSR, Cp, Ct`), or a **single Ct**
used at every flow speed, how its **rotor speed** is set, its **cut-in** and **cut-out** speeds and its
**rated power** (kW).
**Give these to every turbine of this kind**, or **to those of this kind and size**, copies them, as
duplicating does. The rotor speed is either:

- **fixed RPM**: it turns at the operating RPM entered, `ω = 2π·RPM/60`, and the tip speed ratio `ωR/U`
  follows from the inflow; or
- **target TSR**: the RPM is varied to hold the tip speed ratio entered (**best** takes that of the row
  with the greatest Cp), `ω = TSR·U/R`, with no limit on the RPM. The target must lie within the table.

With a Cp table (as fractions of 1), the rotor speed and both flow speeds filled in:

- the inflow `U` is the **mean speed over the swept area**, with the flow profile chosen (for a held
  horizontal axis, of the part at right angles to the disc);
- the tip speed is `ωR`, with `R` half the diameter, or half a square's side;
- Cp and Ct are looked up at the tip speed ratio, by **linear interpolation** between the rows either
  side;
- power is `Cp ½ρAU³` and thrust `Ct ½ρAU²`.

No power is made below cut-in, above cut-out, where Cp is zero, or at a tip speed ratio beyond the ends of
the table, which is not extended. Ct from the table is given only while the rotor is between cut-in and
cut-out and inside the table; a single Ct at all times.

The **Values** table then shows each turbine's inflow, tip speed ratio, RPM, thrust and state. The power
it makes is in the **Power graphs** tab. With a rated power entered it is a column there too, and a
turbine making more than it now is picked out in **red**.

The **Power graphs** tab shows all the turbines, one **platform** or one turbine, chosen from the buttons
or by clicking a name in its table. A turbine on its own counts beside the platforms.

- A **power table** with a row for each platform, its turbines under it, and one for all: **rated** power,
  the greatest instantaneous output in the file (**peak**),
  power **now** and as a share of rated, energy made to now and in the file, **capacity factor**, the
  greatest output and the energy in the file **with no cut-out speed**, the share of records producing,
  and the state now.
- The **power graph** draws a line for each platform and lone turbine, and one for all together; for a
  platform chosen, it and each of its turbines. It is drawn as a **percentage of each line's own rated
  power** (the start), of the rated power of **all** together, or in kW.
- **Energy built up**, the **rotor speed** of a single turbine holding a target TSR, and a band lit while
  **producing**, all over 2 days or 2 weeks about the map's time or the whole file. A click on a graph
  takes the map to that time.
- **How each turbine ran through the file**: its rotor speed, the range of inflow and of tip speed ratio
  it met against the table's, and the share of the records in each state. A turbine that never makes
  power is picked out.

**Rated power** is what you enter for each turbine in the **Coefficients** tab. Percentages and capacity
factor are taken against it. A platform's, and that of all, is the sum of its turbines'. Unless curtailed, power is **not
held to it**: what is above it is shown in **red**, in the tables and where a graph's line goes over the
dashed line of the rating. For a turbine with none entered, the greatest instantaneous output in the
file stands in, marked with `*`, and nothing counts as above it; a platform with only some entered adds
those peaks to them.

**Curtailing.** Tick **Curtail power at the rated power** and a turbine gives no more than its rating:
in faster water `Cp` is brought down in proportion, to `P_rated / ½ρAU³`, until cut-out. The RPM, tip
speed ratio and thrust are left as without it; how a real machine sheds power, and what that does to
its thrust and so its wake, is not modelled. A curtailed turbine is marked in the Values table, and the
share of records it was held is in **How each turbine ran through the file**.

**Tip speed ratios for a size.** `ωR/U` has no units, so a table belongs to a rotor of any size of one
shape. For a table whose ratios were worked out with another size, tick **Scale tip speed ratios to this
size** and enter the table's diameter (or side): each ratio, and the target, is multiplied by the
turbine's size over that one. Turbines given the same figures each scale to their own size. The rated
power is copied as it is.

Each turbine's **Power curve**, in the Coefficients tab, gives its tip speed ratio, RPM, Cp and power
every 0.25 m/s up to 8 m/s, and the inflow at which it reaches its rating, or the most it makes if it
never does.

**With no cut-out speed** each turbine is also worked out as if it went on turning however fast the water:
cut-in still holds, and so do the ends of its table, which a fixed RPM can run off in fast water. Where
that differs from what it makes with its cut-out, a grey line shows it for what is chosen, on the power
and energy graphs. Its percentages are of the rated power with the cut-out, so it can pass 100 %.

The graphs fill [as the playback runs](#figures-as-the-playback-runs) unless **of the whole file** is chosen.
The tab says what each turbine not yet graphed still needs. For the whole file, the flow is read for the model
cell where each turbine stands (for one on a platform, at the platform's axis, so its graph can differ a
little from the Values table), in the background, three cells at once. RPM limits, pitch control, start-up,
losses after the rotor, wakes and blockage are not modelled in these figures.

### Wakes

The water behind each horizontal axis turbine is shaded on the map by how much slower it is, in
the record shown, lying the way the flow goes there; the cursor over a wake says how much and what speed is
left. The **Wakes** tab picks the model (Jensen, Frandsen, Bastankhah & Porté-Agel Gaussian,
double-Gaussian, or either super-Gaussian), the ambient turbulence intensity or a growth rate of your own,
how overlapping wakes add (root-sum-square or linear) and how many diameters are drawn, and lists each
turbine's CT, inflow and centreline speed 5 and 10 diameters down. CT is the turbine's own from
**Coefficients** (its single value, or the table at its tip speed ratio) and otherwise a **placeholder**
(0.52, adjustable), which the table and the map's legend say. A turbine below cut-in or above cut-out, or
in slack water, has no wake. A white dashed line marks where a model's near wake ends; grey stripes are
where it has no answer. These are wind-turbine models: no vertical shear, free surface, seabed, blockage or
support structure; each wake is drawn in plan at its own rotor's hub height; a turbine in another's wake is
not slowed; vertical axis rotors have none. The wake settings are not saved with the turbines. The models,
their sources and how they compare with a flume test are in wake/README.md.

**Induction**, on to start with and ticked on the same tab, adds the flow ahead of each rotor that has a wake and how
the water is turned aside. The strength at the rotor comes from the same CT, by the Unified Blockage Model,
channel momentum theory or the open-water vortex cylinder; the two confined ones take the blockage: the
swept area of the rotor, and of any others on its platform, over the **channel width** set (5,000 m unless
changed) times the depth under it. The shape of the flow is the vortex cylinder's, with:

- the current sheared by the **1/7th power or law of the wall** profile set on the Line and section tab;
- the **seabed and surface** as planes no water crosses (the surface held flat, its rise estimated);
- **rotors acting on one another**: their induction zones add, and one in a wake or beside another is
  slowed, with its wake scaled to match.

The map shades the slowing to 3 diameters ahead and draws streamlines at each rotor's centre height; the
cursor says how far the water there is turned. The tab lists the speed into each rotor with the others
there, how far the streamline passing near each edge has moved out (left, right, over, under), the angle
half a diameter ahead and the surface rise, shows a section along any rotor to scale, and **Save report**
writes these figures as CSV. Each of the three additions can be unticked. Power figures take no account of
any of it. Particles feel it only where **Turbine wakes move particles** is ticked in the Particles
window (see Drifting). These are estimates: none is checked
against a measurement of deflection, and against a flume test the slowing ahead is less than was reported.
What rests on which source is in wake/docs/SOURCES.md.

### Floating turbines

A turbine on its own, or a platform with all it carries, can be moored once its **Held from** is
**Surface** (Layout and values). Choose a layout in its **Mooring** drop-down, in the tables there or in
the **Mooring** tab, which is open only once something is held from the surface:

| Layout | Lines |
|---|---|
| Single point, at the centre | one, toward where the current comes from |
| Two points, fore and aft | to the centre, up and down the current |
| Three lines to the centre | evenly round, the first up the current |
| Four lines to the centre | square to one another, about the current |
| Two anchors, joined to one line | a pair up the current, 60° apart, to a junction with one line to the centre |
| Joined pairs, fore and aft | two such, up and down the current |
| A line to each turbine | one made fast at each turbine of a platform, leading outward |

Each is a starting point, laid out for the current at the time shown with anchors 2.5 depths out (40 to
1,000 m) and lines 1.1 times the straight distance. In the **Mooring** tab every line can then be changed:

- **Made fast** at the centre, at a turbine of the platform, or at a point given across and ahead of the
  centre. With any line off the centre the platform no longer turns with the flow: it is held facing the
  bearing it had, which can be edited.
- Its **anchor**: type a latitude and longitude, drag its mark on the map, or press 📍 and click. **Add
  line** and **Add on map** add more, up to 12; **Fit lengths** refits them all.
- Its **length**, and for the whole mooring the line material and segment length, the fairlead depth and
  the hull's drag area (Cd·A).
- A **junction**: under **Made fast**, send a line **to a new junction** or to one already there. Each
  junction has where its **line up** is made fast, that line's length and optionally its own material, and
  the mass, volume and drag area of what is at the junction (a 500 kg connector to start, a placeholder).
  **Fit lengths** designs a junction 35 % of the way up to the fairleads, 40 % of the way toward its
  anchors. **Remove junction** runs its lines to the platform instead.

- 📌 **fixes** an anchor where it is: it cannot be dragged, retyped or removed, and it stays at that place on
  the ground when the turbine or platform is moved. **Fix all anchors** does every one. Choosing a layout
  afresh replaces fixed anchors too, and a duplicated platform's copies are not fixed.

Anchors stay put on the seabed and lines keep the lengths set: **moving an anchor, or changing a length,
moves the turbine or platform** to where its lines then balance, in slack water too. Its place in the
layout is its *home*, which the anchors are laid out about: moving the turbine itself carries the whole
mooring. A line may be too short to reach home, which draws the platform toward its anchor; lines too
short to reach it between them are named. Adding a line, choosing a layout or **Fit lengths** sets lengths
from the water at home.

**It is drawn, and its power and wakes are worked out, where its mooring has it:** on the map, in the
values table, in the power graphs through the file and in the wakes that move particles. The load is the
thrust of every rotor carried, each from its own coefficients at the speed into it, plus the hull's drag
and the current's push on the lines; a rotor below cut-in or above cut-out adds no thrust, and a rotor
with no coefficients leaves the mooring unplaced.

Running MoorDyn for every record of a file would take hours, so positions come from a **fast model**:
the lines as still-water catenaries, with the current's push on them corrected from MoorDyn runs made
when the mooring changes. In the test mooring, with the usual four runs, it kept within 0.3 m of MoorDyn
in currents, bearings and depths other than those corrected at, and places a month of 10-minute records
in well under a second. For the power graphs the flow is read at every model cell the mooring can reach,
and each record takes the flow of the cell the platform has come to; the graphs say how far that is. For
the record shown MoorDyn is also run where the thing is, for its lines' shape and loads. Lines are drawn
dashed until that is in.

**MoorDyn and the fast model**, in the Mooring tab, sets how much of the work MoorDyn does, for all the
turbines' moorings; it is saved with the turbines.

| Setting | Does | To start with |
|---|---|---|
| Correct on a change | currents each way the fast model is corrected at when a mooring changes: 0 (not corrected) to 4, twice as many MoorDyn runs | 2 speeds, 4 runs |
| Check through the file | solves a record with MoorDyn every week, 24, 12, 6, 3 or 1 hour, 30 or 10 minutes of model time, adds what they show to the correction and places every record again | never |
| MoorDyn for the record shown | every record, 1 record in *N*, or never; **Run it now** does the one shown. Left out, the fast model places things alone and there are no new line shapes or loads | every record |

Checks run in the background once the Turbines window has read the flow through the file, and the tab
and graphs then say how far the fast model was from MoorDyn at the records checked, before and after
taking them in. On a two-rotor platform on three chains over January 2027, 31 daily checks found it
0.12 m out on average and 0.84 m at most, and 0.26 m at most afterwards (the same records, so that last
figure flatters it). Every 10 minutes is 4,320 MoorDyn runs for 30 days: minutes in a release build, far
longer in an unoptimised one.

**In the record shown** has a **side view** through the depth, as in the Moorings window: surface, seabed,
current profile, each line's shape and its tension at the platform, the rotors and the thrust, along the
current, across it or through any one line. Below it are the distance from home, the forces, each line's
tension and anchor loads and a plan. **Try a load of your own** works out one thrust, current and depth
that you enter, without changing the map.

This is deliberately simple:

- Each record is a state of rest, whatever came before: no waves, turbulence, rotor dynamics, snatch loads
  or the time taken to swing with the tide. The hull's drag is `½ ρ Cd·A |u| u` on the surface current.
- The anchors' seabed is taken flat, at the depth at home. As elsewhere in the power figures, a platform's
  rotors take the flow at its axis in the graphs. The section plots of the Turbines window, where
  turbines are laid out, show them at home.
- The platform is **kept upright and level**: it does not pitch, roll, yaw or heave. The thrust is a
  horizontal force, so the tipping moment a real platform feels is left out, as is the turning moment of
  rotors that push unequally or of lines made fast off the centre, and the lines' downward pull on its
  draft (reported, not applied).
- No lines or junctions are shared between platforms, and a junction has one line up.
- The fast model places a platform on junctions by finding where each junction rests among elastic
  catenaries, so it takes longer than with lines straight to the platform: usually some thousandths of
  a second, now and then a few tenths. It is then found beside the window, which carries on, and the
  platform follows as soon as it is in.
- While something is being dragged MoorDyn is not started, and the figures through the file are not
  worked out again; both follow when the mouse is let go.
- There is no CSV of the positions or line loads through time.
- The starting figures (76 mm studless chain, fairleads 4 m down, Cd·A 40 m²) are placeholders, not those
  of any platform. **No tension is compared with a line's strength.**
- A mooring with every line slack can rest in many places; the search starts from home. A note says where a
  line is pulled straight and stretching. **NOT balanced** means the search ended with more than 3 % of the
  push (or 1 kN) left over: do not use its figures.

Design, checks and what is not verified: docs/multipoint-mooring.md and
docs/floating-turbine.md.

### Saving turbines

Turbines and platforms are saved and loaded with everything else from the **File** menu, **Save assets…** and
**Load assets…** ([Saving and loading assets](#saving-and-loading-assets)). Nothing is saved by itself: turbines
not saved are lost when the app closes, and redrawing a group's line keeps its turbines where they are on the map. Figures worked out from the model
are not saved, so a file can be loaded on any model file covering the same water. A file with a mooring does
not open in older versions.

### Working with the plots

The plots show the same stretch of the line, so zooming or moving one moves them all.

| Pointer | Does |
|---|---|
| rest on a plot | reads that point, marked on every plot and on the map |
| rest on the line on the map | marks that point on the plots |
| wheel | zooms along the line about the pointer; sideways wheel (or Shift and wheel) pans |
| wheel or drag on a value scale | zooms or moves that plot's values, which otherwise fit what is shown |
| drag | pans |
| click | pins a point: its figures stay on the plots, its place on the map; click it again to remove it |
| double click | the whole line again, with the values fitted |
| drag the bar under a plot | makes it taller or shorter |

**Zoom in**, **Zoom out**, **Whole line** and **Unpin** do the same from buttons. Zoomed in, the window
gives the discharge or the net kinetic power through just the stretch shown, which is also drawn white on
the map. The level is always the model's, in the mesh cells under the line. `--transect "LON,LAT;LON,LAT"`
opens the window on a line.

## ADCP data

**ADCP (F)** opens a window that reads five-beam files from a Nortek Signature (`.ad2cp`, written for the
Signature 500) and shows the flow measured, and, once you say where it was, marks the instrument on the
map.

1. **Open files…**, choosing one or several. They are read in the background, up to four at once, and the
   plots fill as they arrive.
2. Files of the same instrument and cell layout are joined in time order as one **record**; others are
   listed under **Record** to choose between. It opens on the one with the most flow.
3. Choose the **Average** (1 min, 5 min, 15 min, 1 h), what to **Show**, and a time to profile.

| Plot | Shows |
|---|---|
| Colours | time along, height above the instrument up: speed, direction, east, north, up (four beams), up (vertical beam), echo amplitude or correlation. The white line is the water surface |
| Depth-averaged speed | mean over the cells that have a velocity, which are fewer when the water is low |
| Water above the instrument | from the pressure |
| Profile | speed and direction against height at the picked time; **Figures** lists them with east, north and up |

Wheel zooms the time of all three, dragging pans, clicking picks the profile's time, double-click shows
the whole record.

### Where it was

The files carry no position. Under **Location**, type the latitude and longitude (decimal degrees, or
degrees and minutes, with N S E W or a sign) and press **Set**, or press **Place on map** and click the
map. A cyan triangle with the instrument's serial number then marks it, and clicking the mark opens its
record. **Show on map** moves the map to it, **Clear** removes it. The place is remembered for that
record (its serial number and cell layout) between runs, in `%LOCALAPPDATA%\fvcom\adcp_sites.json`.
`--adcp-at LON,LAT` gives it from the command line to records that have none.

### On the model's time

The model's times and the instrument's clock are both taken as UTC. **If the model's dates overlap the
record's, the two are shown at the same time, automatically:**

- the model's time is marked on the ADCP plots, and the profile is the instrument's at that time;
- the ADCP plots open on the stretch both cover, and follow the model's time as it plays;
- the instrument's mark on the map shows an arrow and the depth-averaged speed and direction it measured
  (five minutes around that time), beside the model's own arrows;
- clicking a time on an ADCP plot takes the map's flow to it, as picking a time on the time series does.

**If they do not overlap, nothing is linked:** the ADCP window stands alone, says what dates the model
covers, and the instrument is still marked on the map at its location. Where the model's file is one
[month of a run](#months-of-a-run), clicking a time on an ADCP plot opens the month that holds it.

### What is done to the data

- A beam's cell is left out below the **least correlation** (50 %), and where side lobes reach the
  surface: farther along the beam than there is water above.
- **Tilt and bin mapping:** each beam's velocity is taken at the same heights, using the heading, pitch
  and roll of that ping. A strongly tilted head loses the top of the water: at 18° pitch one beam leans
  43° from vertical, and heights above about 0.73 of the depth are not reached by it.
- East, north and up come from the **instrument's own beam matrix** (in the file) and Nortek's rotation,
  from all four slanted beams. The vertical beam gives its own vertical velocity, with the horizontal flow
  it sees through the tilt removed.
- A cell of an average is shown only if at least a quarter of its pings were sound.
- **Directions are those of the instrument's heading**, magnetic unless it was set otherwise. Enter the
  local **declination** (east positive) for true directions.
- **Times are by the instrument's clock**, whose zone the file does not give.

Only burst records in beam coordinates with four slanted beams are read; averaged (`AVG`) records,
other coordinate systems and other makes are not. This is the basic flow: no turbulence quantities,
waves or despiking.

On a bottom frame at 18° pitch, 13 days of data give a mean vertical velocity of 0.01 m/s in tides to
4.5 m/s, and the four slanted beams agree with the vertical beam to 0.03 m/s (rms, one-minute means);
without the tilt correction the vertical is out by 0.4 m/s. Only one-minute sums are kept in memory, and
three files of 2.7 GB in all were read in about 2 s from a warm disk cache on a 14-thread PC.

## Tides

**Tides (U)** opens a window that fits tidal constituents (amplitude and phase) to the water level and
the depth-averaged current of any number of ADCP records and model points. It is a Rust port of
[UTide](https://github.com/wesleybowman/UTide) (see `src/tide/`), checked against UTide itself (below).

**Data.** Every record loaded in the [ADCP window](#adcp-data) is listed, with its water depth (from the
pressure, with the minutes out of the water left out) and depth-averaged current. A **model point** is a cell
of the mesh: **Add the map's chosen point** takes the cell whose [time series](#time-series-at-a-cell) is open, or
type a longitude and latitude. A point starts with the month of the open file; **Add the other months of
*year*** streams the rest of that year (three files at a time, from the folders named `<year>_month_<n>`) and
joins them, which is what separates close constituents: a month tells M2, S2 and N2 apart, K1 and P1 need
about half a year, and the table says how many days each constituent needs (⚠ where the record is too short).
Latitude comes from the instrument's place (set in the ADCP window) or the cell; an instrument with none is
asked for one.

**Analysis.** Choose *water level* or *current* (the current gives ellipses), a trend if wanted, the
averaging (1, 10, 30 or 60 min) and the constituents: **M2 N2 S2 K2 O1 K1 P1 Q1** by default, *all the record can
separate* (UTide's automatic choice by the Rayleigh criterion), or tick your own. From the default or your own
list, a record too short to tell them all apart is fitted with those it can, taken in order of importance
(M2, S2, N2, K1, O1, K2, P1, Q1), and the window names the rest. The limit is a fit that magnifies noise more
than five times; with the default eight that affects records of less than about three weeks. The table gives each
constituent's period, amplitude (or ellipse), Greenwich phase with 95 % intervals, percent energy and
signal-to-noise ratio; those under 2 are grey and left out of the fitted curve, as UTide does. Below are the
observed series with the tidal fit and the residual (wheel zooms, drag pans, double-click shows it all), and
for a current the ellipses. **Save the table…** writes a CSV.

**What is the same as UTide.** Ordinary least squares with nodal and satellite corrections and Greenwich
phase, the linearised confidence intervals scaled by the residual's band-averaged spectrum (FFT for even
sampling, Lomb-Scargle where there are gaps), percent energy, SNR, and reconstruction. Not done: robust fitting,
Monte-Carlo intervals, inference of constituents. The constituent table is UTide's (MIT licence).
`tools/make_utide_fixtures.py` records 15 cases solved by UTide 0.3.1 and `cargo test tide` requires the Rust
fit to match them (amplitudes, phases, ellipses, intervals, energies, SNR, reconstructions), to better than
1e-8 relative. The linear algebra is written here; `cargo build --features nalgebra` uses the nalgebra crate
instead.

`--tides` opens the window at start with the `--point` cell (and any `--adcp` records); `--tides-year` also
streams that point's other months. With `--screenshot` it waits for them.

## Recording video

Press **V** (or **Record**) to start and again to stop. The file is named
`fvcom_<model date>_<time>`, its full path is shown when saved, nothing is ever overwritten and no
other software is needed. The **Video** menu at the top sets how and where:

| Item | Does |
|---|---|
| **Save recordings to…** | chooses the folder; until then it is the folder `fvcom` was started from |
| **Recording options…** | opens the window below |

<img src="images/recording-options-window.jpg" width="340" alt="The Recording options window">

| Option | Choices | |
|---|---|---|
| File type | MP4 (default), animated GIF, PNG images | PNG images go into a new folder as `frame_00001.png`, … |
| Quality | High, Standard, Small file | sharpness of MP4, colour accuracy of GIF; PNG is always exact |
| Picture size | as on screen, 75 %, 50 % | |
| Frames per second | 10, 15, 24, 30, 60 | GIF is limited to 25 |
| Playback speed | 1 min/s to 3 h/s | model time per second of video; the same setting as in the playback bar |
| Length | to the end of the file, or a number of model hours | **V** stops it sooner |
| File names start | `fvcom` | the model date and time are added |

- The folder and options are remembered between runs (in `%LOCALAPPDATA%\fvcom\video.txt`), except
  the playback speed. **Reset to defaults** restores them and keeps the folder.
- The window says how long the video from the time shown will be.
- GIFs are large and slow to make: six seconds of the map was 62 MB as a GIF against 0.6 MB as MP4
  (PNG frames, 200 MB). Keep GIFs short, or reduce the size and frame rate.
- The recording drives the clock, from the time shown. Each frame is taken only once its data,
  particles, routes and imagery have loaded and the encoder is ready, so a slow connection or encoder
  makes recording take longer without making the video stutter.
- The video shows the map with its labels, not the toolbars, at the size the map has on screen when
  recording starts. Windows open over the map appear in it: close or collapse those you do not want. Enlarge the window first for a larger video.
- You can pan, zoom and drop particles while recording; it appears in the video.
- Keep the window on screen: a minimised window may not draw. Stop with V or by closing the window;
  killing the process (Ctrl+C) leaves an unplayable MP4.
- The velocity field changes once per record; particles move on every frame.
- Recording uses the 10-minute series, not restart snapshots.

From the command line, `--record` takes its file type from the name (`.gif`; no extension for a
folder of PNG images; otherwise MP4) and ignores the saved options. This records three hours of drift
and exits:

```powershell
fvcom --time 1800 --drop=-64.40,45.355 --record drift.mp4 --minutes 180
```

## Command line

`fvcom --help` lists everything. Positions are `LON,LAT` in degrees, west negative
(`--drop=-64.4,45.35`).

**Which file**

| Option | Default | |
|---|---|---|
| `--server` (`FVCOM_SERVER`) | none | `user@host` holding the file. With `--path` the file opens directly, as `--file` does; alone it only fills in the sign-in window, and the [opening screen](#the-opening-screen) shows |
| `--port` (`FVCOM_PORT`) | what `ssh` would use | SSH port of the server |
| `--key` (`FVCOM_KEY`) | what `ssh` would use | private key file |
| `--ssh` | off | read the server by running commands, for a server with no SFTP service (see [Servers without SFTP](#servers-without-sftp)); the default is SFTP |
| `--path` | | the model output file on the server, by full path. Needs `--server`: alone it is an error |
| `--file` | | a model output `.nc` on this computer |
| `--list` | | print the file's variables and exit |
| `--info` | | print a summary, and the time and data taken to read four records, then exit |

With no model data named (no `--file`, and no `--server` with `--path`) the opening screen shows; `--list`, `--info`,
`--screenshot` and `--record` have no screen to choose on, so they stop with a message saying to use `--file`, or
`--server` and `--path`.

**View**

| Option | Default | |
|---|---|---|
| `--time` | 0 | first record shown, from 0 |
| `--layer` | 0 | 0 depth average, 1 the uppermost sigma layer, and so on |
| `--lon`, `--lat`, `--zoom` | Minas Passage | map centre and zoom |
| `--base` | `satellite` | or `chart` |
| `--bathymetry`, `--datum` | none, estimated | a [survey](#bathymetry-survey) GeoTIFF (elevations or picture); how far below mean sea level its zero is, m |
| `--tiles`, `--attribution` (`FVCOM_TILES`, `FVCOM_ATTRIBUTION`) | Sentinel-2 cloudless | any `{z}/{x}/{y}` Web Mercator source you are licensed to use |
| `--point` | | open the time series of that cell |
| `--transect "LON,LAT;LON,LAT"` | | open the [Turbines window](#turbines-window) on a line |
| `--transect-velocity` | | with `--transect`: show the velocity through it, with a `power` or `log` flow profile |
| `--power-density`, `--pmax` | off, 20 | show the [power density](#power-density); the top of its colour scale, kW/m² |
| `--play` | | start playing |
| `--playback` | 10 | model minutes per second of playback or video |

**Colours, contours, arrows, mesh**

| Option | Default | |
|---|---|---|
| `--colormap`, `--reverse` | `plasma` | `viridis`, `inferno`, `cividis`, `turbo`, `blues`, `greys` |
| `--vmin`, `--vmax` | 0, 4 | speeds at the ends of the scale, m/s |
| `--bands`, `--smooth` | 0, off | colour steps (up to 40); smooth shading |
| `--contours M/S` | off | contour lines this far apart |
| `--contour-colour`, `--contour-width`, `--contour-style`, `--contour-major` | auto, 1.1, solid, 0 | styles are `solid`, `dashed`, `dotted` |
| `--arrow-colour`, `--arrow-size`, `--arrow-spacing` | auto, 1, 28 | colours are `auto`, `scale`, a name or `#RRGGBB` |
| `--streamlines` | off | draw the direction as [streamlines](#streamlines) instead of arrows |
| `--mesh`, `--mesh-colour`, `--mesh-style` | off, auto, solid | mesh edges |

**Particles**

| Option | Default | |
|---|---|---|
| `--drop` (repeatable), `--advance MIN` | | release particles and run on; with `--screenshot` their positions are printed |
| `--step S` | 10 | tracer time step, s |
| `--sphere D` (repeatable), `--density`, `--force-step` | 1025, 5 | make them spheres of diameter `D` m: one value for all, or one per drop with `0` = tracer |
| `--attract LON,LAT[,WATCH_M]` (repeatable, in order) | | the shared chain |
| `--attract-each "LON,LAT;LON,LAT;…"` (repeatable) | | one chain per particle, the i-th for the i-th `--drop` |
| `--watch`, `--route-depth` | 0, 8 | circle for attractors that give none, m; preferred depth of routes, m |
| `--speed`, `--force` | 1, 10 | a tracer's speed (m/s) and a sphere's thrust (N) toward attractors |
| `--fade` | 6 | tracks vanish after this many model hours; 0 keeps them |
| `--layout` | | drop a [particle layout](#particle-layouts): a saved name or a `.json` file |
| `--tracks FILE` | | with `--screenshot`: also [save the tracks](#saving-tracks), `.csv` or `.geojson` |
| `--track-every S` | 60 | seconds between saved positions; 0 for every one kept. Less than 60 is interpolated |

**Output**

| Option | Default | |
|---|---|---|
| `--screenshot out.png` | | save the window once everything has loaded, print drawing times, exit |
| `--adcp FILE` | | open the [ADCP window](#adcp-data) on an `.ad2cp` file; repeat for several |
| `--adcp-at LON,LAT` | | with `--adcp`: [where the instrument was](#where-it-was), for records that have no place yet |
| `--tides` | | open the [Tides window](#tides) at start, with the `--point` cell and any `--adcp` records |
| `--tides-year` | | with `--tides`: also stream the other months of the `--point`'s year |
| `--mooring`, `--mooring-at LON,LAT` | | open the [Moorings window](#moorings): `float`, `instrument`, `three-leg`, `surface`, `multipoint`, `bridle` or a saved `.json` of one or several moorings, or of saved assets. `--mooring-at` moves a single one |
| `--mooring-run MIN` | | run it (the first, of several) through the whole file at this interval; with `--screenshot` the figures are printed |
| `--record out.mp4`, `--minutes`, `--fps` | to the end of the file, 30 | record from `--time` (after any `--advance`), exit; `.gif` or a folder name also work |

## The data

- `ua`, `va`: **depth-averaged** velocity at element centres, at the file's output interval
  (10 minutes in these runs). Direction is the compass bearing the water is moving **toward**.
- Times come from `Itime`/`Itime2` and are labelled UTC (the file's time zone attribute is not
  checked). Each record is a mean over the interval ending at its stamp; the clock places it at the
  middle of that interval.
- **Sigma layers** (Plot Data, keys 0–2, or `--layer`) are read from `u`, `v` in the main output if
  present, otherwise from the month's `restart_0001.nc` snapshots (weekly). Only the layer on screen is
  read. A layer is described as upper, middle or lower by how far down its middle is.
- **The 2027 runs have no layer velocities.** `u` and `v` are zero in all 60 restart snapshots while
  `ua`/`va` are not, and the main output omits them (`NCAV_VELOCITY = F`). The executable is
  `fvcom_2D`, so these appear to be 2-D runs. Choosing a layer says so instead of drawing zeros.
  Layer maps need output from a 3-D build of FVCOM with velocity output turned on.

## Speed and responsiveness

Measured 2026-11-27 with the January 2027 run (113,293 nodes, 221,816 triangles, 4464 records) on an
Intel Core Ultra 5 225H, 1280 × 820 window, the server reached over a VPN with about 46 ms round trips.
Your connection will differ.

| | |
|---|---|
| Open a file on the server | about 3 s (5 MiB) |
| First velocity field, then each further record | about 2.5 s, then 1 s (2.1 MiB each) |
| Open a local file | under 0.5 s |
| Time series of a cell for a month, over the VPN | about 10 s, alongside the first field |
| The same on the server's own network, a cell not read lately (measured 2026-12-05, June 2026 run) | first part in about 3.5 s, all in 8 to 15 s over four connections; 46 to 54 s over one |
| Finding a place in the mesh | under 0.01 ms; 2.7 ms looking at every triangle (measured 2026-12-05) |
| The fast model placing a platform on joined lines | usually 7 to 9 ms, 99 in 100 under 0.25 s, the worst of 600 random layouts 0.35 s; lines straight to it about 1 ms (same) |
| Building the current layer on screen | 3 to 7 ms at the opening view or zoomed far out, 7 to 12 ms with smooth steps and contours (measured 2026-12-03) |
| Routes to one attractor | about 3 s, in the background |
| A turbine's power through a month of records | 2 ms, in the background; 20 turbines are all ready in about 40 ms (measured 2026-12-03 on made-up records) |
| Wakes of 20 turbines, each record | under 0.5 ms; about 3 ms with the root-finding super-Gaussian (same) |
| The flow about the rotors with seabed, surface and one another (induction), each new record | 2 ms for 2 rotors, 8 ms for 12, 19 ms for 24, 46 ms for 48; three times that with every mirror image from the elliptic integrals (measured 2026-12-05, made-up layouts) |
| 200 tracers through ten minutes among 48 rotors | about 40 ms of work, a frame holding it to about 25 ms; 118 ms in one frame before (same, a made-up steady current) |

How it stays quick:

- **Only what is shown is read.** For netCDF-4 files the list of where each record lies is read once,
  level by level, and each record is then requested in a single batch of byte ranges (`chunks.rs`).
- **Requests are pipelined**, thousands at a time for a cell's series, which on a server is read over
  up to four connections at once (ten over all streams together): its values lie all through the file,
  and the server fetches from several places far sooner than one after another. Where they lie is
  remembered for the next cell.
- **Places are found in the mesh through a tree of boxes** (`finder.rs`), so that a click, or a
  turbine dragged off its line, does not look through every triangle.
- **The current layer is built on all cores and kept** until the view, record or style changes, so
  moving the pointer or particles costs little (`app/layer.rs`).
- **Particles are worked in parallel**, a stretch of records at a time. Six hours of 200 tracers took
  20 ms on the 14-thread PC above, 200 spheres 0.2 s (a made-up current on an 80,000-triangle mesh).
- **Records are fetched ahead** of playback and the most recent 96 are held (48 for files with layers).
- **Turbine power is worked out in the background**, the records shared among threads, one job at a
  time for each turbine, so dragging one does not stall the window. **Wakes** are kept while nothing
  about them changes, and those of the root-finding super-Gaussian are worked on all cores.
- **Threads are shared.** What is worked out while a frame is drawn (the current layer, wakes,
  particles) uses one pool of every core. Moorings on screen and turbine power share a second, and
  long mooring runs have a third, each leaving two cores to the window and, on Windows, running below
  the usual priority. A small fourth places floating turbines with the fast model, which a frame waits
  no more than a fiftieth of a second for (`pools.rs`).
- Everything slow (reading, tiles, routes, moorings, turbine power, video encoding) runs off the
  window's thread.

If playback waits for data: the connection is the limit. At about 2 MiB/s a record a second arrives,
which keeps up with 10 min/s; faster speeds wait. A local copy of the file has no such limit. Smooth
shading and contours take the most drawing time.

## Troubleshooting

| Message or symptom | What to do |
|---|---|
| "The server is not yet trusted" | connect once with `ssh user@host` in a terminal and accept the host key |
| "No SSH key was accepted: enter the password" | set up a key, or type the password in **Load SFTP** or **Load SSH** |
| "This server seems to have no SFTP service" | use **Load SSH…** (or `--ssh`), which reads by running commands |
| "the server has no `dd` command" (or `ls`) | **Load SSH…** needs `dd` and `ls` on the server; use **Load SFTP…** if it has an SFTP service |
| "the file is shorter than expected" | the file on the server changed or was cut short while it was read; load it again |
| "the server stopped answering" | the connection is up but nothing came for two minutes; load the file again |
| "the password for … was refused" | load the file again with the right password |
| "No layer velocity data" | the run has none; press 0 for the depth average |
| "zoom in to see mesh edges" | edges are drawn once 20,000 triangles or fewer are on screen |
| Map tiles missing | check the internet connection; cached areas still draw |
| Window flickers or will not open | Windows uses DirectX 12; try `WGPU_BACKEND=vulkan` |
| "No FVCOM data loaded." on the map | no model file is open: use **File > Load local…**, **Load SFTP…** or **Load SSH…** |
| "Windows protected your PC" | the program is not code-signed: **More info**, then **Run anyway** ([Download and run](#download-and-run)) |
| "could not start `ssh` (is OpenSSH installed?)" | add **OpenSSH Client** under Settings › System › Optional features |
