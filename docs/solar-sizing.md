# Solar sizing for a Maine December

A camera on a pole with no mains power runs from a panel and a LiFePO4
battery. December is the sizing month in Maine: the days are shortest and
snow can cover the panel. This page shows the method, a worked table and the
cold limits that matter more than panel size.

## Inputs

| Input | Value | Mark |
|---|---|---|
| Tool | [PVGIS][pvgis] 5.2, from the European Commission's Joint Research Centre | Reported |
| Radiation database | Not stated here. PVGIS picks a default database by location. The PVGIS API page gives PVGIS-NSRDB as the database for the Americas between 60° north and 20° south in version 5.2 | Reported, the [PVGIS API page][pvgis-api] |
| Site | Central Maine, about latitude 44.1, longitude −70.2 | Assumption |
| Panel | 50 W, facing south, tilted 60 degrees | Assumption |
| System loss in PVGIS | 14 percent | Assumption |
| PVGIS in-plane irradiation, average December | 2.99 kWh per square metre a day | Reported, [PVGIS][pvgis] |
| PVGIS output, 50 W panel, average December | 0.13 kWh a day | Reported, [PVGIS][pvgis] |
| PVGIS year-to-year spread for December | About 8 percent | Reported, [PVGIS][pvgis] |
| Charge path loss, controller and battery round trip | Multiply by 0.90 | Assumption |
| Snow month | 60 percent of an average December | Assumption |
| Battery reserve | 5 days, using 80 percent of the pack | Assumption |

A rough cross-check of the PVGIS output by hand: 0.05 kW times 2.99 kWh per
square metre a day times 0.86 gives 0.129 kWh a day. Calculated.

## The steps

1. PVGIS gives 130 Wh a day from a 50 W panel in an average December.
2. After charge path losses, 130 × 0.90 gives 117 Wh a day at the load.
3. Spread over 24 hours, 117 ÷ 24 gives 4.9 W of continuous load.
4. In a snow month at 60 percent, the panel gives about 70 Wh a day, or 2.9 W.

Step 1 is the reported PVGIS figure. Steps 2 to 4 are calculated.

PVGIS gives a year-to-year spread of about 8 percent for December. Reported,
[PVGIS][pvgis]. The snow month assumed here takes off 40 percent, so the bad
case is snow on the panel, not a cloudy year.

To size for your own site, rerun PVGIS at your latitude, longitude and tilt.
Note the radiation database you use. Then repeat the steps.

## Panel and pack by load

Panel for an average December = Wh a day ÷ 117 × 50.
Panel for a snow month = Wh a day ÷ 70 × 50.
Pack = Wh a day × 5 ÷ 0.8.

| Load | W | Wh a day | Panel, average December | Panel, snow month | 5 day pack |
|---|---|---|---|---|---|
| Lean camera and network link | 4 | 96 | 41 W | 69 W | 600 Wh |
| Nominal camera and network link | 7 | 168 | 72 W | 120 W | 1,050 Wh |
| Camera, network link and a small computer | 10 | 240 | 103 W | 171 W | 1,500 Wh |
| Upper bound | 20 | 480 | 205 W | 343 W | 3,000 Wh |

Every panel and pack value in the table is calculated from the steps above.
The loads are assumptions for planning. A draw of 3.5 to 7 W for a wired
camera and its network link is unverified. Check it with a DC watt meter on
your own parts.

## What a 50 W panel carries

In an average December a 50 W panel carries the 4 W load with 21 Wh a day to
spare. It does not carry 7 W. It cannot carry 20 W. Calculated.

Recovery after dark days matters more than reserve. After a 5 day dark spell
at 7 W the pack is down 840 Wh. A 200 W panel makes 468 Wh a day, a surplus
of 300 Wh over the load, so it refills the pack in about 2.8 days. A 100 W
panel makes a surplus of 66 Wh a day and takes about 13 days. Calculated.

## A battery camera held awake

Some battery cameras sleep between events to save power. A bridge that keeps
a video session open to such a camera may keep it awake. The Neolink project
says that to save battery its bridge has to disconnect from the camera when
the camera is idle. Reported, the [Neolink page][neolink]. How much a held
camera draws is unverified, see the open checks. Until you have measured it,
size the panel for a continuous draw.

| Figure | Value | Mark |
|---|---|---|
| A 6 W panel in an average December at the same site | About 14 Wh a day, or 0.585 W | Calculated: 117 × 6 ÷ 50, then ÷ 24. It assumes the same tilt and the same charge path loss |
| The same panel in a snow month | About 0.35 W | Calculated: 0.585 × 0.60 |
| An example sheet figure for a battery camera: 8 days of recording at 3 frames a second on a 72 Wh pack | 0.375 W, 9 Wh a day | Calculated: 72 ÷ 8 ÷ 24. The sheet figure is an Assumption. Use the figure on your own camera's sheet |
| A camera held awake at a higher frame rate than its sheet figure assumes | Higher than the sheet figure, amount unknown | Unverified, see the open checks |
| A planning bracket for a camera held awake | 1 to 2 W, or 24 to 48 Wh a day | Assumption. Unverified, see the open checks |

The sheet figure and the bracket differ by a factor of about 3 to 5. In an
average December only the sheet figure fits under what the 6 W panel gives.
In a snow month neither fits. Calculated. A watt meter settles it. Measure
your own camera while the bridge holds it, at the frame rate you will use.
Then run it outdoors for seven days.

## The cold

LiFePO4 is one kind of lithium-ion cell, so the lithium-ion limits below
apply to it. Reported, [Battery University BU-205][bu-205].

| Limit or normal | Value | Mark |
|---|---|---|
| Lithium-ion charging | Not permitted below 0 °C. Reduce the charge current below 5 °C | Reported, [Battery University BU-410][bu-410] |
| Lithium-ion discharge | Permitted from −20 °C to 60 °C. Colder than −20 °C is outside the limit for the pack | Reported, [Battery University BU-410][bu-410] |
| Self-heating packs | Renogy's guide says its 12 V 100 Ah heated pack warms the cells when a charger is connected and the cells are at 5 °C or colder. It asks for a charger current above 15 A. At 14.4 V that is about 216 W, more than a small panel gives | Reported, [Renogy's guide][heated]. The wattage is Calculated |
| Camera low limit | Read it on your own camera's sheet. −10 °C is used below as an example | Assumption |
| Mean daily low at NOAA station USC00174566, Lewiston, Maine, close to the site point | −6.4 °C in December, −11.3 °C in January. The file gives 20.4 °F and 11.6 °F | Reported, [NOAA 1991 to 2020 monthly normals][noaa-normals] |
| Days with a low at or below 0 °C, 32 °F | 27.1 in December, 30.0 in January | Reported, [NOAA 1991 to 2020 monthly normals][noaa-normals] |
| Days with a low at or below −17.8 °C, 0 °F | 0.7 in December, 5.2 in January | Reported, [NOAA 1991 to 2020 monthly normals][noaa-normals] |
| Lowest daily low in the station's record | −33.3 °C, on three days: February 18, 1923, January 19, 1925 and January 20, 1994. The file ends on April 30, 2010 | Reported, [NOAA daily summaries][noaa-daily] |

The six normals above come from a short record. The normals file flags each
one R and counts 11 years of data for it. NOAA's readme gives R as
Representative: at least 10 years with enough data by the WMO standard, with
gaps filled by estimates from nearby stations. The station's daily file
holds December lows for 1991 to 2001 and January lows for 1991 to 2002.
After 2002 it holds one low, on January 25, 2006. Reported, the
[normals file][noaa-normals], [NOAA's readme][noaa-readme] and the
[daily file][noaa-daily].

The January mean low, −11.3 °C, is below a −10 °C camera limit. A camera
that draws a few watts in a small housing warms itself and may still run. It
is then outside its rating on an average January night. Unverified, see the
open checks.

Decide battery placement and heating before panel size. A pack that will not
charge below 0 °C gains nothing from a bigger panel on a cold morning.

## Open checks

| Claim | How to check it |
|---|---|
| Your camera and network link draw 3.5 to 7 W | DC watt meter on your own parts |
| A battery camera held awake by a bridge draws less than your panel gives | Watt meter while the bridge holds the camera, at the frame rate you will use. Then seven days outdoors |
| Your camera runs below its rated low limit | Cold start test with your own camera at the January mean low for your site |

## Sources

The NOAA, Battery University, Renogy and Neolink sources were read on
December 30, 2026.

- European Commission, Joint Research Centre, [PVGIS][pvgis] and its
  [API page][pvgis-api].
- NOAA National Centers for Environmental Information,
  [U.S. Climate Normals][noaa-product]. The station file is
  [USC00174566, 1991 to 2020 monthly normals][noaa-normals]. Its flags are
  explained in the [readme for the normals files][noaa-readme].
- NOAA National Centers for Environmental Information, Global Historical
  Climatology Network daily summaries, station file
  [USC00174566][noaa-daily].
- Battery University, [BU-205: Types of Lithium-ion][bu-205] and
  [BU-410: Charging at High and Low Temperatures][bu-410].
- Renogy, guide
  [Self-Heating vs. Low-Temperature Protection Lithium Battery][heated].
- The bridge project [QuantumEntangledAndy/neolink][neolink], Neolink.

[pvgis]: https://re.jrc.ec.europa.eu/pvg_tools/en/
[pvgis-api]: https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/using-pvgis-5/api-non-interactive-service_en
[noaa-product]: https://www.ncei.noaa.gov/products/land-based-station/us-climate-normals
[noaa-normals]: https://www.ncei.noaa.gov/data/normals-monthly/1991-2020/access/USC00174566.csv
[noaa-readme]: https://www.ncei.noaa.gov/data/normals-monthly/1991-2020/doc/Readme_By-Variable_By-Station_Normals_Files.txt
[noaa-daily]: https://www.ncei.noaa.gov/data/daily-summaries/access/USC00174566.csv
[bu-205]: https://batteryuniversity.com/article/bu-205-types-of-lithium-ion
[bu-410]: https://batteryuniversity.com/article/bu-410-charging-at-high-and-low-temperatures
[heated]: https://www.renogy.com/blogs/buyers-guide/self-heating-vs-low-temperature-protection-lithium-battery
[neolink]: https://github.com/QuantumEntangledAndy/neolink
