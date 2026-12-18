# Bongo Net Tow Operations
Zooplankton are collected at standard NES-LTER transect stations (L1–L11) and near the Martha's Vineyard Coastal Observatory (MVCO) during seasonal transect cruises using a 61-cm diameter bongo net with 335 µm and 150 µm mesh nets. A single oblique tow is conducted at each station at approximately 1.5-2.0 knots, with wire payout and retrieval following standard NOAA EcoMon protocols (Jossi et al. 2005). Target maximum tow depth is 5 m above the seafloor or 200 m, whichever is shallower. Each station is generally sampled with a single oblique tow per cruise, though on rare occasions a station may be sampled more than once. Detailed bongo tow protocols are described in the NES-LTER zooplankton abundance data package [knb-lter-nes.25] and zooplankton sample inventory [knb-lter-nes.24], both available in EDI. 

Temperature and depth are recorded throughout each net tow using instruments attached to the bongo net frame or wire, to document tow depth and characterize water-column conditions during zooplankton sampling. Three instruments have been used over the course of the time series: a Star-Oddi DST centi-TD temperature-depth recorder (TDR), which has been the primary instrument since 2018; a SeaBird SBE19plus V2 CTD, deployed on two cruises; and a Kongsberg Simrad PX MultiSensor deployed alongside the TDR beginning with cruise AE2426 (fall 2024). These observations provide environmental context for zooplankton sampling, document the depth trajectories of individual net tows, and support analyses of water-column structure, sampling depth, and depth-integrated zooplankton abundance.

Prior to cruise AR99 (winter 2026), a 30-cm ring net (20 µm mesh) was deployed on the same wire as the bongo net; temperature-depth observations from these deployments are included within the corresponding bongo tow record and are identified by bongo cast labels beginning with "B" (e.g., B1, B2). Starting with cruise AR99, the ring net has been deployed independently (vertical tow) and its measurements are recorded as separate casts. These ring-net casts are identified by cast labels beginning with "R" (e.g., R1, R2) rather than "B". Only the TDR is currently deployed on ring-net tows; PX and CTD measurements are not available for these deployments.

# Instrument Deployment

Deployment procedures vary by sensor type and cruise. Instrument-specific deployment procedures are described below. 

## Star-Oddi DST centi-TD TDR 

The Star-Oddi DST centi-TD temperature-depth recorder (TDR) has been the primary environmental sensor throughout the time series and has been deployed on most cruises since 2018. Prior to each zooplankton net tow, the instrument is programmed using SeaStar software and mounted within a protective housing at the center of the bongo net frame. The TDR records temperature and depth throughout the deployment at a nominal sampling interval of 1 second. Following recovery of the net, data are offloaded using SeaStar software and archived in their original file formats (.DAT and .xlsx). Instrument serial number (9446, 9447, or 11871) is recorded for each deployment and included in the dataset. Although the target sampling interval is 1 second, sampling intervals occasionally differ because of instrument configuration or operational issues; the sampling interval for each deployment is provided in the data table (nes-lter-bongo-tdr.csv).

## SeaBird SBE19plus V2 CTD

A SeaBird SBE19plus V2 CTD (SN 8120) was mounted on the bongo wire during two cruises (EN668 and EN706). For these deployments, the CTD was mounted inverted on the towing wire above the bongo net frame, with the sensor end oriented upward, so that sensors sampled undisturbed water during the upcast. This orientation was used because downcast measurements may be affected by turbulence from the nets and towing weight, and by a delay before the pump reaches full flow in the upper water column. Users are therefore encouraged to use upcast measurements from CTD deployments. The CTD recorded pressure-derived depth, temperature, conductivity, and density at 4 Hz (0.25-second intervals). Raw data were stored in SeaBird CNV format. Sea-Bird software default quality-control flags were not retained because they provided no meaningful information for this dataset. These measurements were collected during bongo net tows and should not be confused with routine shipboard CTD casts conducted during NES-LTER cruises. 

## Kongsberg Simrad PX MultiSensor

Beginning in fall 2024 (cruise AE2426), a Kongsberg Simrad PX MultiSensor (SN 274571) has been deployed alongside the TDR to provide real-time bongo net depth while also recording temperature. The PX sensor is attached to the chain connecting the bongo frame and towing weight. Depth and temperature data are transmitted acoustically in real time and received by a hydrophone deployed approximately 2 m below the surface. Data are acquired using TV80 software and archived as semicolon-delimited CSV files following each bongo net tow. For most cruises, depth and temperature are recorded at 2-second intervals. During cruise AR99 (winter 2026), the sampling interval was 4 seconds. Because signal reliability decreases at shallow depths, the PX sensor is generally not deployed at MVCO, L1, and occasionally L2. Consequently, PX observations are most commonly available for stations L3-L11. 

## Concurrent Instrument Deployments

Some cruises included simultaneous deployment of multiple instruments, allowing direct comparison of independent depth and temperature measurements collected during the same tow. During cruise EN706, the TDR and CTD were deployed concurrently. Beginning with cruise AE2426, the PX sensor has been routinely deployed alongside the TDR. These overlapping deployments provide opportunities to evaluate consistency among instruments and quantify instrument-specific differences in measured depth and temperature. 

# Instrument Evaluation and Calibration

Depth measurements from the TDR exhibit instrument drift over time, resulting in systematic bias in recorded depths. To quantify these differences, a per-cast depth offset was estimated for each TDR deployment. Offset estimates were determined using all available depth information, including concurrent PX sensor measurements, bongo-wire CTD deployments, calibration deployments in which the TDR was attached to the ship's CTD rosette, and evaluation of the TDR depth record itself. For deployments lacking an independent depth reference, offsets were estimated from the expected near-surface depth at deployment and recovery and from visual evaluation of the depth profile.  

Offset values are provided in the companion table (nes-lter-bongo-tdr-offsets.csv). A positive offset indicates the TDR under-recorded depth (too shallow) and should be added to correct the recorded depth; a negative offset indicates the TDR over-recorded depth (too deep). Depth offset corrections are estimates and are not applied to the published TDR table (nes-lter-bongo-tdr.csv), which contains raw, uncorrected depth values. Users may apply the provided offsets to generate depth-corrected profiles if desired. 

Calibration deployments in which the TDR was attached to the ship's CTD rosette were conducted during selected cruises (AT46, AR92, EN712, EN715, and EN720) to evaluate agreement between TDR-derived and CTD-derived depth measurements. These deployments were independent of the bongo-wire CTD deployments conducted during cruises EN668 and EN706. 

# Instrument Performance and Known Limitations

Two TDR units accounted for most of the time series and showed progressive drift in opposite directions: SN 9447 (2018-2023) overestimated depth (recorded too deep), with offset corrections increasing in magnitude from -1.3 m in 2018 to -10.5 m by 2023, consistent with cumulative drift toward over-reading pressure. SN 11871 (2023-2026) showed the inverse behavior, with positive offsets increasing from +1.7 m in early 2024 to +6.5 m by summer 2026. Raw (uncorrected) minimum recorded depth for SN 11871 showed a positive relationship with deployment date, corresponding to an estimated drift of approximately 2.4 m/year. A third unit, SN 9446, was used on two cruises (EN644, EN687) and required only minimal correction (0-4 m). Beginning in 2024, concurrent PX and TDR deployments provided additional opportunities to evaluate TDR depth.

# Dataset Coverage and Sampling Caveats

Temperature and depth observations are available from 22 NES-LTER cruises conducted between 2018 and 2026. Instrument availability varied among cruises. TDR data are available for 23 transect cruises and are not available for cruises EN661 and EN695. Bongo-wire CTD data are available for two cruises (EN668 and EN706); for EN668, CTD measurements provide the only depth and temperature record because the TDR was not deployed. PX sensor data are available for 8 cruises: AE2426, EN727, AR88, AR92, AR95, AR99, HRS2601, and HRS2609. Three opportunistic WHOI Joint Program student cruises (AR32, AR38, and AR63) included bongo net deployments on the NES-LTER transect, but no TDR, CTD, or PX measurements were collected during those cruises. In addition, cruises AR28B, AR31A, AR34B, AR39B, AR61B, and AR66B consisted exclusively of non-quantitative vertical ring-net (30-cm, 150 µm mesh) deployments conducted in collaboration with OOI and therefore do not contain associated TDR, CTD, or PX observations.

Every effort is made to sample all NES-LTER main line stations (L1-L11) and MVCO during dedicated NES-LTER transect cruises. Weather, sea state, or operational constraints occasionally prevent sampling at planned stations. Occasionally, the bongo net hits the seabed during the tow, resulting in missed samples when there is no time to redeploy. As a result, data for certain stations may be limited or unavailable. Such occurrences are documented in cruise logs and cast notes where applicable. 

Where no instrument-derived maximum tow depth is available, the companion NES-LTER zooplankton abundance data package [knb-lter-nes.25] estimates maximum tow depth from wire payout and wire angle for the purpose of depth-integrated abundance calculations; see that package's methods for details. 

# Data Flags

Cast-level data quality issues are recorded in the note\_code column of each instrument table. Values used across the TDR, CTD, and PX sensor tables include: late\_start (instrument began recording after the net entered the water), early\_end (instrument stopped recording before the net was retrieved), no\_max\_depth (maximum tow depth was not captured), hit\_bottom (TDR table only; the net contacted the seafloor and no zooplankton sample was collected but TDR data exists), and typo\_corrected (CTD table only; a metadata error identified in the raw file and corrected during processing; does not indicate a data quality issue). The note_detail column provides a free-text description for each flagged cast. A blank note\_code indicates no issue was noted.

# Data Processing and Quality Control

Raw data from the TDR, CTD, and PX sensors were imported, standardized, and quality-controlled in R (v4.5.2) using custom scripts available at https://github.com/cabanelas/nes-lter-tdr-bongo. Processing included assigning cruise, station, and cast identifiers; standardizing timestamps to UTC where necessary; identifying deployment phases (pre-deployment, downcast, and upcast) from depth trajectories; and trimming profiles to deployment and recovery times recorded in shipboard logs. Quality control included verification of metadata against electronic cruise event logs and bongo tow logsheets, inspection of depth and temperature values for consistency and reasonable ranges, and evaluation of profile completeness. Casts with anomalous durations, shallow maximum depths, missing downcast or upcast phases, large temporal gaps, or other irregularities were reviewed manually and documented in the note\_code and note\_detail fields. Missing values were assigned as NA where appropriate.

Maximum tow depths derived from TDR, CTD, and PX observations are used in the companion NES-LTER zooplankton abundance data package [knb-lter-nes.25] for depth-integrated abundance calculations.

# Data Package Assembly

Data package assembly with metadata templates was completed in R, with documentation available at https://github.com/WHOIGit/nes-lter-bongo-profiles

# Differences from previous version

This is the first version of this data package. It includes temperature and depth profiles from 24 NES-LTER transect cruises spanning 2018–2026. 

# Related packages

This package complements the NES-LTER transect zooplankton abundance data package [knb-lter-nes.25] by providing the tow trajectory and environmental context for abundance calculations. Other related packages include the NES-LTER event log data package [knb-lter-nes.20] and zooplankton sample inventory [knb-lter-nes.24], which contains bongo tow metadata. Additional zooplankton and micronekton abundance data collected using the Isaacs-Kidd Midwater Trawl are also available [knb-lter-nes.34]. Hydrographic profiles collected during dedicated shipboard CTD casts are available separately through  Rolling Deck to Repository (R2R; rvdata.us). These shipboard CTD casts are distinct from the bongo-wire CTD measurements included in this package.

# References

Jossi, J. W., Griswold, C. A., Prezioso, J., Taylor, M., & O’Reilly, J. 2005. Ecosystem Monitoring Program: Survey Operations Manual. United States National Marine Fisheries Service Northeast Fisheries Center (U.S.); NOAA technical memorandum NMFS F/NEC-xx. http://globec.whoi.edu/BCO-DMO/Reports/Bongo-OperationsManual-2005.doc (Accessed 2026-12-02).
