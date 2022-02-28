```
netcdf uas_Amon_UKESM1-0-LL_arise-sai-1p5_r1i1p1f1_gn_200001-200002 {
dimensions:
	time = UNLIMITED ; // (2 currently)
	lat = 144 ;
	lon = 192 ;
	bnds = 2 ;
variables:
	double time(time) ;
		time:bounds = "time_bnds" ;
		time:units = "days since 1850-01-01" ;
		time:calendar = "360_day" ;
		time:axis = "T" ;
		time:long_name = "time" ;
		time:standard_name = "time" ;
	double time_bnds(time, bnds) ;
	double lat(lat) ;
		lat:bounds = "lat_bnds" ;
		lat:units = "degrees_north" ;
		lat:axis = "Y" ;
		lat:long_name = "Latitude" ;
		lat:standard_name = "latitude" ;
	double lat_bnds(lat, bnds) ;
	double lon(lon) ;
		lon:bounds = "lon_bnds" ;
		lon:units = "degrees_east" ;
		lon:axis = "X" ;
		lon:long_name = "Longitude" ;
		lon:standard_name = "longitude" ;
	double lon_bnds(lon, bnds) ;
	double height ;
		height:units = "m" ;
		height:axis = "Z" ;
		height:positive = "up" ;
		height:long_name = "height" ;
		height:standard_name = "height" ;
	float uas(time, lat, lon) ;
		uas:standard_name = "eastward_wind" ;
		uas:long_name = "Eastward Near-Surface Wind" ;
		uas:comment = "Eastward component of the near-surface (usually, 10 meters)  wind" ;
		uas:units = "m s-1" ;
		uas:original_name = "mo: (stash: m01s03i209, lbproc: 128)" ;
		uas:cell_methods = "area: time: mean" ;
		uas:cell_measures = "area: areacella" ;
		uas:history = "2022-02-28T09:09:58Z altered by CMOR: Treated scalar dimension: \'height\'." ;
		uas:coordinates = "height" ;
		uas:missing_value = 1.e+20f ;
		uas:_FillValue = 1.e+20f ;

// global attributes:
		:Conventions = "CF-1.7 CMIP-6.2" ;
		:activity_id = "ARISE" ;
		:branch_method = "standard" ;
		:branch_time_in_child = 59400. ;
		:branch_time_in_parent = 59400. ;
		:creation_date = "2022-02-28T09:09:58Z" ;
		:cv_version = "ARISE v0.1" ;
		:data_specs_version = "01.00.33" ;
		:experiment = "stratospheric sulfate aerosol injection to reduce global-mean surface temperature to 1.5 degrees Celsius above piControl" ;
		:experiment_id = "arise-sai-1p5" ;
		:external_variables = "areacella" ;
		:forcing_index = 1 ;
		:frequency = "mon" ;
		:further_info_url = "None" ;
		:grid = "Native N96 grid; 192 x 144 longitude/latitude" ;
		:grid_label = "gn" ;
		:history = "2022-02-28T09:09:58Z ; CMOR rewrote data to be consistent with ARISE, CF-1.7 CMIP-6.2 and CF standards.;\n",
			"2022-02-28T09:09:57Z MIP Convert v2.2.1.dev0+trunk.r10202, Python v3.8.12, Iris v3.1.0, Numpy v1.21.2, cftime v1.5.1.1." ;
		:initialization_index = 1 ;
		:institution = "Met Office Hadley Centre, Fitzroy Road, Exeter, Devon, EX1 3PB, UK" ;
		:institution_id = "MOHC" ;
		:mip_era = "ARISE" ;
		:mo_runid = "suite" ;
		:nominal_resolution = "250 km" ;
		:parent_activity_id = "ScenarioMIP" ;
		:parent_experiment_id = "ssp245" ;
		:parent_mip_era = "CMIP6" ;
		:parent_source_id = "UKESM1-0-LL" ;
		:parent_time_units = "days since 1850-01-01" ;
		:parent_variant_label = "r1i1p1f2" ;
		:physics_index = 1 ;
		:product = "model-output" ;
		:realization_index = 1 ;
		:realm = "atmos" ;
		:source = "UKESM1.0-LL (2018): \n",
			"aerosol: UKCA-GLOMAP-mode\n",
			"atmos: MetUM-HadGEM3-GA7.1 (N96; 192 x 144 longitude/latitude; 85 levels; top level 85 km)\n",
			"atmosChem: UKCA-StratTrop\n",
			"land: JULES-ES-1.0\n",
			"landIce: none\n",
			"ocean: NEMO-HadGEM3-GO6.0 (eORCA1 tripolar primarily 1 deg with meridional refinement down to 1/3 degree in the tropics; 360 x 330 longitude/latitude; 75 levels; top grid cell 0-1 m)\n",
			"ocnBgchem: MEDUSA2\n",
			"seaIce: CICE-HadGEM3-GSI8 (eORCA1 tripolar primarily 1 deg; 360 x 330 longitude/latitude)" ;
		:source_id = "UKESM1-0-LL" ;
		:source_type = "AOGCM AER BGC" ;
		:sub_experiment = "none" ;
		:sub_experiment_id = "none" ;
		:table_id = "Amon" ;
		:table_info = "Creation Date:(25 Feb 2022) MD5:41a59d67308a44517bf89c12b3ae1dac" ;
		:title = "UKESM1-0-LL output prepared for ARISE" ;
		:tracking_id = "ARISE/8f8b9d1d-d08e-4ed0-86ff-ce3482a6cd7f" ;
		:variable_id = "uas" ;
		:variable_name = "uas" ;
		:variant_label = "r1i1p1f1" ;
		:license = "ARISE data produced by MOHC is licensed under the Creative Commons Attribution 4.0 International License." ;
		:cmor_version = "3.6.1" ;
}
```