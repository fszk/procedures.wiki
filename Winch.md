## Winch length vs. CTD depth

### _e.g. on Gaia Blu_
The winch indicated a cable length that was not matching the CTD depth. **The value was less important than depth** (e.g. 48 m of cable, 50 m for CTD depth), and the difference increased when the profile was deeper. The CTD depth is robust and reliable, inferred from the pressure sensor **_(REF: decibar incertitudes, depth equivalence, TEOS functions)_**, while the length of the cable, digitally calculated from the winch parameters, has proven to be unreliable from a safety point of view. The risk is to bring the probe to the bottom if used without the CTD information. Repeated observations have shown that the difference increases with depth (e.g. approximately 5 m difference at 100 m depth, 50 m at 1000 m, and up to 300 m at 3000 m,  see **Fig. 1.**). 

Example: the bottom is at 3000m, the winch payout is programmed at 2900m "to stop before", but in reality the bottom will reached at 2700m of cable.


The main recommendation that emerged from the practice on board is to check systematically the difference between the unrolled cable length of the wind and the CTD depth given from the pressure sensor. Once a stable correspondence between the cable length and the CTD depth has been established empirically, a simple procedure could be, for each profile:

1. check the local depth using the acoustic multibeam data<br>_e.g. 677m_ 
2. round down to the nearest decade<br>e.g. if 677m consider _670m_
3. subtract a safety distance<br>e.g. 40m, corresponding to the altimeter range: 670m - 40m = _630m_
4. find its correspondence with the cable length (**_empiric_**)<br>e.g. according to our observations, 630m of depth corresponds to 600m of cable
5. report the value of 600 in the payout field, **_and not 630_**, in order to ensure that the probe will safely stop at a maximum depth reasonably distant from the bottom
6. start the profile<br>_slowly first, at 20 m/min_, then faster, at 40 m/min, then up to 60 m/min = 1 m/s.
7. continue to monitor the CTD value and the difference with the winch length
8. once close to the bottom area<br>_e.g. the winch unrolled 550m and the downcast continues_<br>slow the descent to 40 m/min, then 20 m/min, and increment the payout value with precaution<br>_e.g. from 600 to 620_ and be ready to stop at anytime
8. check if the altimeter catches the bottom: the bottom should be detected at a distance of 50 to 30 meters
9. if the altimeter does not catch the bottom: stop the profile, proceed to the final operations, and prepare to upcast
9. if the altimeter responds well, use its value to finish the profile by stopping at a security distance of 10-15 meters
10. proceed to the final operations (measurements, closure of bottles, ...), and prepare to upcast

<img src="https://github.com/fszk/instruments/blob/main/pres_verr_CRUISE_REPORT.png" width="500">


**Fig. 1.** Example of difference between winch length and CTD depth. The difference is not constant, but increases with depth.