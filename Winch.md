## Winch length vs. CTD depth

### _e.g. on Gaia Blu_
The winch indicated a cable length less than the depth of the CTD, even at shallow depths (e.g. for 50 m on the CTD and 48 m on the winch). The depth of the CTD is robust and reliable, inferred from the pressure sensor, while the length of the cable, digitally calculated from the winch parameters, has proven to be unreliable from a safety point of view because it is risky, if used alone without the CTD information , to bring the probe to the bottom. Repeated observations have shown that this difference increases with depth (e.g. approximately 5 m difference at 100 m depth, 50 m at 1000 m, and up to 300 m at 3000 m).
The main recommendation that emerged during the practice on board concerns the use of the winch and checking the difference between the unrolled length and the CTD depth. Once the definitive correspondence between the cable length and the CTD depth has been established, a simple procedure could be, during the implementation for each profile:

1. check the local depth using the multibeam (_e.g. 677m_),
2. round down to the nearest decade (e.g. if 677m consider _670m_),
3. subtract a safety distance (e.g. 40m, corresponding to the altimeter range): 670m - 40m = _630m_
4. consider this depth value, and find its correspondence with the length of the cable (e.g. according to our observations, 630m of depth corresponds to 600m of cable)
5. _report the payout value of 600 in the payout field_, and not the depth of 630, in order to ensure that the maximum depth of the descent will be at a reasonable safety distance from the bottom
6. start the profile (_slowly, at 20 m/min_, then faster, at 40 m/min, up to 60 m/min = 1 m/s). Continue to monitor the CTD value and its difference with the winch.
7. once the descent is close to be completed, when the probe has reached the bottom area (e.g. payout of 600, CTD depth of 630 m, multibeam depth of 670 m), _slow the descent to 40 m/min_, then 20 m/min, while increasing the payout value with precaution (e.g. change the payout from 600 to a more important value, _e.g. 620_).
8. check if the altimeter catches the distance to the bottom: it should be seen at a distance of 50 to 30 meters
9. if the altimeter responds well, use its value to finish the profile and stop it at a security distance of 10-15 meters

<img src="https://github.com/fszk/instruments/blob/main/pres_verr_CRUISE_REPORT.png" width="500">


Fig. Example of difference between winch length and CTD depth. The difference is not constant, but increases with depth.