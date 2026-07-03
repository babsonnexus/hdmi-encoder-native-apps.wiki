Deploying this solution results in more than a hundred stations over many providers and apps. While this is what is available through this repository, that would not stop you from being able to get additional stations through existing and other apps, as discussed [here](https://github.com/babsonnexus/hdmi_encoder_native_apps/wiki/General-%E2%80%90-Stations-%E2%80%90-Adding-New).

The following stations list is valid as of **2026-07-03**.

* **NBC / Comcast**
  * Local NBC
  * NBC News NOW
  * NBC Sports
  * Bravo (East and West)
  * Bravo Vault
  * Real Housewives Vault
  * Telemundo
  * Telemundo al Dia
  * Telemundo Deportes AHORA
  * Telemundo Noticias AHORA
  * Universo (East and West)

* **Versant**
  * MS NOW
  * CNBC

* **CBS / Paramount / Skydance**
  * Local CBS
  * CBS News
  * CBS Sports HQ
  * 48 Hours
  * <strike>Judge Judy</strike> [REMOVED 2026-07-03]
  * Hot Bench
  * Golazo! Network
  * Inside Edition
  * 60 Minutes
  * Entertainment Tonight (ET)
  * UEFA Champions League
  * Car Chase
  * CBS News New York
  * CBS News Los Angeles
  * CBS News Baltimore
  * CBS News Bay Area
  * CBS News Boston
  * CBS News Chicago
  * CBS News Colorado
  * CBS News Detroit
  * CBS News Miami
  * CBS News Minnesota
  * CBS News Philadelphia
  * CBS News Pittsburgh
  * CBS News Sacramento
  * CBS News Texas
  * VH1 _[Roku Only]_
  * BET _[Roku Only]_
  * CBS Sports Network

* **ABC / ESPN / Disney**
  * ESPN
  * ESPN2
  * ESPNU
  * SEC Network
  * ACC Network
  * ESPNews
  * ESPN Deportes
  * Glee
  * Disney Animated Classics
  * Disney Throwbacks
  * The Simpsons
  * ABC News Live
  * Disney Playtime

* **Fox**
  * Local Fox
  * Fox News
  * FS1
  * FS2
  * Big 10
  * Fox Weather
  * Fox Business
  * Fox Deportes
  * TMZ
  * Fox Soul
  * The Masked Singer
  * LiveNOW from FOX

* **PBS**
  * Local PBS
  * Local PBS Subnet(s)
  * PBS Kids

* **NFL**
  * NFL Network
  * NFL Channel

* **Discovery Networks**
  * HGTV
  * Magnolia Network
  * Food Network
  * TLC
  * Discovery
  * Travel Channel
  * Investigation Discovery
  * Cooking Channel
  * Animal Planet
  * OWN
  * Science Channel
  * Discovery Life
  * Destination America
  * American Heroes
  * Discovery Turbo

* **Time Warner/Turner**
  * CNN
  * CNN International
  * CNN Headline News (HLN)
  * TBS (East and West)
  * TNT (East and West)
  * truTV (East and West)
  * TCM (East and West) _[Roku Only]_

* **HBO** [Uses "Deep Linking" method]
  * HBO
  * HBO Hits
  * HBO Comedy
  * HBO Movies
  * HBO Drama

* **A&E Global Media - A&E Family**
  * A&E
  * The First 48
  * Live PD Presents
  * Crime 360
  * Storage Wars
  * Chaos on Cam
  * Duck Dynasty
  * Crime Cults Killers
  * Cold Case Files
  * Home.Made.Nation
  * Tiny House Nation

* **A&E Global Media - History Family**
  * History
  * UnXplained Zone
  * Deal Zone
  * Ax Men
  * Classic Car Auctions
  * Ice Road Truckers
  * Military Heroes
  * Modern Marvels
  * Torque
  * Xtreme Outdoor

* **A&E Global Media - FYI Family**
  * FYI
 
* **A&E Global Media - Lifetime Family**
  * Lifetime
  * Lifetime Movies Love & Drama
  * Lifetime Movies Favorites
  * Dance Moms
  * Matched Married Meet
  * Perform

* **AMC Global Media**
  * AMC
  * BBC America _[Roku Only]_

Additional details are discussed elsewhere, but of note:

* NBC/Comcast has additional stations available depending upon your physical location and station provider, but the number and which ones is completely variable. As such, listings have not been included for those, but the existing configuration/plugin can be easily reused with just a variable selection.

* When NBC/Comcast spun off Versant for stations like MS NOW, CNBC, USA, SyFy, etcetera, they also moved into their own apps. Unfortunately, some of those apps appear to suffer from poor engineering and either cannot log in, cannot remember TVE credentials, crash on a regular basis, or some combination thereof and other issues, or they are missing entirely. Due to these situations, many stations are being excluded at this time.

* ABC/Disney retired all their native TVE apps in 2024 (aside from ESPN and some custom streams on Disney+), as did CBS/Paramount/Skydance minus the core CBS app and the VH1/BET apps on Roku (although the latter may be eliminated in the near future). As such, it is not possible to get those providers' stations using this method unless you have a cable/OTT app with them. Without something like that, it's recommended to use **[PrismCast](https://github.com/hjdhjd/prismcast)** for these stations.

* Fox has additional exclusive stations for FoxOne subscribers. Much like with NBC, the existing configuration/plugin can be used in order to have those.

* PBS is the most variable as the number of subnets and which ones changes considerably market-to-market. The included configuration and stations can be used as the basis for getting the remaining subnets.

* ESPN now owns NFL Network. It is highly likely in the future that NFL Network and Channel will be completely integrated into the ESPN app, necessitating an update for that app and its stations.

* Other users may submit their own configurations/plugins and/or app-based stations for some of the listed above and others they may create, and those will be added to the base model. Should that occur, and you want those stations, you will need to do an update as outlined elsewhere.