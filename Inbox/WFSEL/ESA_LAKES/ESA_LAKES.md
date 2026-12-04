## Assessing HydroLAKES Field Distribution Similarity by Week

To determine if by-week anomaly measurements can be compared, regression analysis must be used to assert distribution similarity by-week under HydroLAKES Field groupings:

```python
HYLAK_FIELDS = {
	"area": HylakField(
		field_id="lake_area_m2",
		long_name="Lake Area",
		units="m2",
		display_units="km2",
		unit_scale=1e0,
		display_unit_scale=1e6,
		lower_bound=100e6,
		upper_bound=500e6,
	),
	"volume": HylakField(
		field_id="vol_total_m3",
		long_name="Total Lake Volume",
		units="m3",
		display_units="km3",
		unit_scale=1e0,
		display_unit_scale=1e9,
		lower_bound=0.5e9,
		upper_bound=5e9,
		),
	"depth": HylakField(
		field_id="depth_avg_m",
		long_name="Average Depth",
		units="m",
		display_units="m",
		unit_scale=1e0,
		display_unit_scale=1e0,
		lower_bound=5e0,
		upper_bound=20e0,
		),
	"elevation": HylakField(
		field_id="elevation_m",
		long_name="Elevation",
		units="m",
		display_units="m",
		unit_scale=1e0,
		display_unit_scale=1e0,
		lower_bound=None,
		upper_bound=500e0,
		),
	"latitude": HylakField(
		field_id="pour_lat_deg",
		long_name="Pour Point Latitude",
		units="degrees",
		display_units="degrees",
		unit_scale=1e0,
		display_unit_scale=1e0,
		lower_bound=None,
		upper_bound=50e0,
		),
}
```

### Strategy
In order to determine which lakes are present at each week within each group, I need to compute a season and interest range for each lake