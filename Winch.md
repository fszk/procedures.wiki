## Winch length vs. CTD depth

### _e.g. on Gaia Blu_
The winch indicated a cable length less than the depth of the CTD, even at shallow depths (e.g. for 50 m on the CTD and 48 m on the winch). The depth of the CTD is robust and reliable, inferred from the pressure sensor, while the length of the cable, digitally calculated from the winch parameters, has proven to be unreliable from a safety point of view because it is risky, if used alone without the CTD information , to bring the probe to the bottom. Repeated observations have shown that this difference increases with depth (e.g. approximately 5 m difference at 100 m depth, 50 m at 1000 m, and up to 300 m at 3000 m).
The main recommendation that emerged during the practice on board concerns the use of the winch and checking the difference between the unrolled length and the CTD depth. Once the definitive correspondence between the cable length and the CTD depth has been established, a simple procedure could be, during the implementation for each profile:

1. check the local depth using the multibeam<br>_e.g. 677m_ 
2. round down to the nearest decade<br>e.g. if 677m consider _670m_
3. subtract a safety distance<br>e.g. 40m, corresponding to the altimeter range: 670m - 40m = _630m_
4. consider this depth value, and find its correspondence with the length of the cable<br>e.g. according to our observations, 630m of depth corresponds to 600m of cable
5. report the payout value of 600 in the payout field, _and not 630_, in order to ensure that the maximum depth will be at a reasonable safety distance from the bottom
6. start the profile<br>_slowly first, at 20 m/min_, then faster, at 40 m/min, then up to 60 m/min = 1 m/s.
7. continue to monitor the CTD value and its difference with the winch
8. once close to the bottom area<br>_e.g. the winch unrolled 550m_<br>slow the descent to 40 m/min, then 20 m/min, and increment the payout value with precaution<br>_e.g. from 600 to 620_
8. check if the altimeter catches the bottom: the bottom should be detected at a distance of 50 to 30 meters
9. if the altimeter does not catch the bottom: stop the profile, proceed to the final operations, and prepare to upcast
9. if the altimeter responds well, use its value to finish the profile by stopping at a security distance of 10-15 meters
10. proceed to the final operations (measurements, closure of bottles, ...), and prepare to upcast

<img src="https://github.com/fszk/instruments/blob/main/pres_verr_CRUISE_REPORT.png" width="500">


Fig. Example of difference between winch length and CTD depth. The difference is not constant, but increases with depth.