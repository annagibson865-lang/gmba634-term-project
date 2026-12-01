# Which facility type should receive extra food inspectors in Chicago?

## Who decides what
The Chicago health department manager decides which facility type receives extra inspectors.

## Data
- Publisher: City of Chicago (Chicago Department of Public Health), City of Chicago data portal
- Link: https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5
- Date accessed: November 22, 2026
- License or terms: The portal lists the license as "See Terms of Use". I did not read the terms text, so I treat them as unverified.
- Repo rule: LINK ONLY

## What one row means
Each row in the filtered data represents one Canvass or License inspection at a Chicago facility with a result of Fail, Pass, or Pass w/ Conditions.

## What I did in my tool (Excel or Tableau)
- Columns I kept: inspection_id, facility_type, risk, inspection_type, results
- Filters: inspection_type = Canvass and License only; results = Fail, Pass and Pass w/ Conditions only; inspection dates after January 1, 2024 (set in the download link)
- Pivot: rows facility_type, columns results, values Count of inspection_id. A second copy of the same pivot shows the values as % of Row Total.
- Rows after my filters: 28,377
- Check pivot: I expected 28,377 and found 28,377
- Pivot files: analysis/chicago-food-inspections-pivot.csv (counts) and analysis/chicago-food-inspections-percent-pivot.csv (same pivot shown as % of Row Total, where the 23.4% comes from)

## What the numbers show
```
Count pivot (Count of inspection_id)
Count of inspection_id	Column Labels			
Row Labels	Fail	Pass	Pass w/ Conditions	Grand Total
1023 CHILDERN'S SERVICES FACILITY	BLANK	2	1	3
ADULT DAY SERVICE	1	2	BLANK	3
ADULT DAYCARE	BLANK	7	BLANK	7
Adult Family Care Center	1	2	BLANK	3
AFTER SCHOOL PROGRAM	BLANK	1	BLANK	1
Airport Lounge	BLANK	BLANK	2	2
A-Not-For-Profit Chef Training Program	BLANK	2	BLANK	2
ASSISTED LIVING	2	1	1	4
Assisted Living Senior Care	2	1	BLANK	3
Bakery	103	227	67	397
BANQUET	1	12	BLANK	13
BANQUET HALL	3	11	2	16
BANQUET HALL/CATERING	1	2	BLANK	3
banquets	1	1	BLANK	2
BAR	1	BLANK	BLANK	1
BREWERY	1	BLANK	BLANK	1
BUTCHER, DELI	1	BLANK	BLANK	1
CAFETERIA	BLANK	2	BLANK	2
Catering	24	123	25	172
CATERING/CAFE	BLANK	BLANK	1	1
CHARTER	BLANK	3	BLANK	3
CHARTER SCHOOL	4	25	3	32
CHILDRENS SERVICES FACILITY	1	2	BLANK	3
Children's Services Facility	255	1042	117	1414
CHURCH	BLANK	BLANK	1	1
CHURCH KITCHEN	2	1	BLANK	3
CHURCH/SPECIAL EVENTS	BLANK	3	BLANK	3
COFFEE KIOSK	BLANK	1	BLANK	1
COFFEE ROASTER	BLANK	BLANK	1	1
COFFEE SHOP	BLANK	3	BLANK	3
COMMISARY	BLANK	BLANK	2	2
COMMISSARY	2	1	1	4
CONVENIENCE STORE	BLANK	BLANK	1	1
CONVENIENT STORE	BLANK	1	BLANK	1
COOKING CLASS	BLANK	1	BLANK	1
COOKING SCHOOL	BLANK	13	BLANK	13
CPS (CHARTER)	BLANK	1	BLANK	1
CULINARY KITCHEN	BLANK	2	1	3
CULINARY SCHOOL	BLANK	1	BLANK	1
DAY CARE 2-14	BLANK	3	BLANK	3
DAYCARE	2	9	1	12
Daycare (2 - 6 Years)	41	174	13	228
Daycare (Under 2 Years)	5	15	5	25
DAYCARE 2 YRS TO 12 YRS	2	1	BLANK	3
Daycare Above and Under 2 Years	111	413	34	558
Daycare Combo 1586	4	13	1	18
Daycare Night	BLANK	1	BLANK	1
DINING HALL	1	5	BLANK	6
DISTRIBUTION WAREHOUSE	BLANK	2	BLANK	2
donut shop	BLANK	1	BLANK	1
ENTERTAINMENT VENUE	1	BLANK	BLANK	1
EVENT CENTER	BLANK	1	BLANK	1
EVENT SPACE	BLANK	2	1	3
FOOD HALL	BLANK	2	1	3
FROZEN DESSERT PUSHCARTS	BLANK	1	BLANK	1
GAS STATION	4	7	BLANK	11
GAS STATION STORE	BLANK	1	BLANK	1
GAS STATION/RESTAURANT	1	BLANK	BLANK	1
Golden Diner	17	81	19	117
Grocery & Restaurant	BLANK	1	2	3
Grocery Store	529	1288	381	2198
GROCERY STORE/COOKING SCHOOL	BLANK	3	BLANK	3
GROCERY STORE/GAS STATION	3	4	1	8
GROCERY STORE/RESTAURANT	BLANK	BLANK	1	1
Grocery(Sushi prep)	BLANK	3	BLANK	3
GROCERY/BAKERY	1	2	BLANK	3
GROCERY/RESTAURANT	1	1	BLANK	2
GROCERY/TAQUERIA	BLANK	1	1	2
GYM STORE	BLANK	BLANK	1	1
HERBAL LIFE	BLANK	BLANK	1	1
HERBALIFE	4	1	1	6
Hospital	26	94	17	137
HOTEL	6	3	1	10
ICE CREAM SHOP	1	2	BLANK	3
JUICE BAR	BLANK	BLANK	1	1
Liquor	33	66	13	112
LIVE POULTRY	BLANK	BLANK	1	1
LIVE POULTRY SLAUGHTER	BLANK	BLANK	1	1
LIVE POULTRY SLAUGHTER FACILITY	1	BLANK	BLANK	1
Long Term Care	86	165	50	301
MFP	BLANK	2	BLANK	2
MOBILE FOOD	BLANK	2	BLANK	2
Mobile Food Dispenser	2	29	BLANK	31
Mobile Food Preparer	80	181	30	291
Mobile Frozen Desserts Vendor	1	16	BLANK	17
Mobile Prepared Food Vendor	2	23	1	26
MOVIE THEATER	2	BLANK	BLANK	2
MUSIC VENUE	BLANK	BLANK	1	1
NAIL SALON	1	BLANK	BLANK	1
Navy Pier Kiosk	2	1	1	4
NURSING HOME	BLANK	3	BLANK	3
PALETERIA	BLANK	2	BLANK	2
POPCORN CORN	BLANK	1	BLANK	1
Pop-Up Establishment Host-Tier II	1	5	BLANK	6
Pop-Up Food Establishment User-Tier II	BLANK	5	1	6
PRIVATE SCHOOL	7	11	3	21
PUBLIC SHCOOL	2	1	BLANK	3
REGULATED BUSINESS	BLANK	3	BLANK	3
REHAB CENTER	1	1	BLANK	2
Restaurant	4495	11086	3630	19211
RESTAURANT/BAR	BLANK	4	BLANK	4
RESTAURANT/GROCERY STORE	1	BLANK	BLANK	1
RETAIL	BLANK	1	BLANK	1
RIVERWALK	1	1	BLANK	2
ROOF TOP	BLANK	3	BLANK	3
ROOF TOPS	BLANK	3	BLANK	3
ROOFTOP	BLANK	7	2	9
ROOFTOPS	1	19	3	23
School	580	1553	251	2384
SENIOR DAY CARE	2	BLANK	BLANK	2
Shared Kitchen	14	46	5	65
Shared Kitchen Supplemental	BLANK	1	1	2
Shared Kitchen User (Long Term)	7	117	18	142
Shared Kitchen User (Short Term)	1	1	BLANK	2
Shelter	1	11	BLANK	12
Special Event	9	38	6	53
STADIUM	3	BLANK	4	7
store	BLANK	5	BLANK	5
SUIT STORE	1	1	BLANK	2
SUPPORTIVE LIVING	2	2	2	6
TAVERN	3	15	4	22
TEACHING SCHOOL	BLANK	1	BLANK	1
THC INFUSED BAKERY	3	BLANK	BLANK	3
THEATER	1	BLANK	1	2
THEATRE	1	BLANK	BLANK	1
UNIVERSITY CAFETERIA	1	1	1	3
VENDING COMMISSARY	1	1	BLANK	2
VFW HALL	2	BLANK	BLANK	2
WAREHOUSE	BLANK	1	BLANK	1
Wholesale	3	9	BLANK	12
youth housing	BLANK	1	BLANK	1
(blank)	9	30	3	42
Grand Total	6529	17106	4742	28377

Percent pivot (same pivot, values shown as % of Row Total)
Count of inspection_id	Column Labels			
Row Labels	Fail	Pass	Pass w/ Conditions	Grand Total
1023 CHILDERN'S SERVICES FACILITY	0.00%	66.67%	33.33%	100.00%
ADULT DAY SERVICE	33.33%	66.67%	0.00%	100.00%
ADULT DAYCARE	0.00%	100.00%	0.00%	100.00%
Adult Family Care Center	33.33%	66.67%	0.00%	100.00%
AFTER SCHOOL PROGRAM	0.00%	100.00%	0.00%	100.00%
Airport Lounge	0.00%	0.00%	100.00%	100.00%
A-Not-For-Profit Chef Training Program	0.00%	100.00%	0.00%	100.00%
ASSISTED LIVING	50.00%	25.00%	25.00%	100.00%
Assisted Living Senior Care	66.67%	33.33%	0.00%	100.00%
Bakery	25.94%	57.18%	16.88%	100.00%
BANQUET	7.69%	92.31%	0.00%	100.00%
BANQUET HALL	18.75%	68.75%	12.50%	100.00%
BANQUET HALL/CATERING	33.33%	66.67%	0.00%	100.00%
banquets	50.00%	50.00%	0.00%	100.00%
BAR	100.00%	0.00%	0.00%	100.00%
BREWERY	100.00%	0.00%	0.00%	100.00%
BUTCHER, DELI	100.00%	0.00%	0.00%	100.00%
CAFETERIA	0.00%	100.00%	0.00%	100.00%
Catering	13.95%	71.51%	14.53%	100.00%
CATERING/CAFE	0.00%	0.00%	100.00%	100.00%
CHARTER	0.00%	100.00%	0.00%	100.00%
CHARTER SCHOOL	12.50%	78.13%	9.38%	100.00%
CHILDRENS SERVICES FACILITY	33.33%	66.67%	0.00%	100.00%
Children's Services Facility	18.03%	73.69%	8.27%	100.00%
CHURCH	0.00%	0.00%	100.00%	100.00%
CHURCH KITCHEN	66.67%	33.33%	0.00%	100.00%
CHURCH/SPECIAL EVENTS	0.00%	100.00%	0.00%	100.00%
COFFEE KIOSK	0.00%	100.00%	0.00%	100.00%
COFFEE ROASTER	0.00%	0.00%	100.00%	100.00%
COFFEE SHOP	0.00%	100.00%	0.00%	100.00%
COMMISARY	0.00%	0.00%	100.00%	100.00%
COMMISSARY	50.00%	25.00%	25.00%	100.00%
CONVENIENCE STORE	0.00%	0.00%	100.00%	100.00%
CONVENIENT STORE	0.00%	100.00%	0.00%	100.00%
COOKING CLASS	0.00%	100.00%	0.00%	100.00%
COOKING SCHOOL	0.00%	100.00%	0.00%	100.00%
CPS (CHARTER)	0.00%	100.00%	0.00%	100.00%
CULINARY KITCHEN	0.00%	66.67%	33.33%	100.00%
CULINARY SCHOOL	0.00%	100.00%	0.00%	100.00%
DAY CARE 2-14	0.00%	100.00%	0.00%	100.00%
DAYCARE	16.67%	75.00%	8.33%	100.00%
Daycare (2 - 6 Years)	17.98%	76.32%	5.70%	100.00%
Daycare (Under 2 Years)	20.00%	60.00%	20.00%	100.00%
DAYCARE 2 YRS TO 12 YRS	66.67%	33.33%	0.00%	100.00%
Daycare Above and Under 2 Years	19.89%	74.01%	6.09%	100.00%
Daycare Combo 1586	22.22%	72.22%	5.56%	100.00%
Daycare Night	0.00%	100.00%	0.00%	100.00%
DINING HALL	16.67%	83.33%	0.00%	100.00%
DISTRIBUTION WAREHOUSE	0.00%	100.00%	0.00%	100.00%
donut shop	0.00%	100.00%	0.00%	100.00%
ENTERTAINMENT VENUE	100.00%	0.00%	0.00%	100.00%
EVENT CENTER	0.00%	100.00%	0.00%	100.00%
EVENT SPACE	0.00%	66.67%	33.33%	100.00%
FOOD HALL	0.00%	66.67%	33.33%	100.00%
FROZEN DESSERT PUSHCARTS	0.00%	100.00%	0.00%	100.00%
GAS STATION	36.36%	63.64%	0.00%	100.00%
GAS STATION STORE	0.00%	100.00%	0.00%	100.00%
GAS STATION/RESTAURANT	100.00%	0.00%	0.00%	100.00%
Golden Diner	14.53%	69.23%	16.24%	100.00%
Grocery & Restaurant	0.00%	33.33%	66.67%	100.00%
Grocery Store	24.07%	58.60%	17.33%	100.00%
GROCERY STORE/COOKING SCHOOL	0.00%	100.00%	0.00%	100.00%
GROCERY STORE/GAS STATION	37.50%	50.00%	12.50%	100.00%
GROCERY STORE/RESTAURANT	0.00%	0.00%	100.00%	100.00%
Grocery(Sushi prep)	0.00%	100.00%	0.00%	100.00%
GROCERY/BAKERY	33.33%	66.67%	0.00%	100.00%
GROCERY/RESTAURANT	50.00%	50.00%	0.00%	100.00%
GROCERY/TAQUERIA	0.00%	50.00%	50.00%	100.00%
GYM STORE	0.00%	0.00%	100.00%	100.00%
HERBAL LIFE	0.00%	0.00%	100.00%	100.00%
HERBALIFE	66.67%	16.67%	16.67%	100.00%
Hospital	18.98%	68.61%	12.41%	100.00%
HOTEL	60.00%	30.00%	10.00%	100.00%
ICE CREAM SHOP	33.33%	66.67%	0.00%	100.00%
JUICE BAR	0.00%	0.00%	100.00%	100.00%
Liquor	29.46%	58.93%	11.61%	100.00%
LIVE POULTRY	0.00%	0.00%	100.00%	100.00%
LIVE POULTRY SLAUGHTER	0.00%	0.00%	100.00%	100.00%
LIVE POULTRY SLAUGHTER FACILITY	100.00%	0.00%	0.00%	100.00%
Long Term Care	28.57%	54.82%	16.61%	100.00%
MFP	0.00%	100.00%	0.00%	100.00%
MOBILE FOOD	0.00%	100.00%	0.00%	100.00%
Mobile Food Dispenser	6.45%	93.55%	0.00%	100.00%
Mobile Food Preparer	27.49%	62.20%	10.31%	100.00%
Mobile Frozen Desserts Vendor	5.88%	94.12%	0.00%	100.00%
Mobile Prepared Food Vendor	7.69%	88.46%	3.85%	100.00%
MOVIE THEATER	100.00%	0.00%	0.00%	100.00%
MUSIC VENUE	0.00%	0.00%	100.00%	100.00%
NAIL SALON	100.00%	0.00%	0.00%	100.00%
Navy Pier Kiosk	50.00%	25.00%	25.00%	100.00%
NURSING HOME	0.00%	100.00%	0.00%	100.00%
PALETERIA	0.00%	100.00%	0.00%	100.00%
POPCORN CORN	0.00%	100.00%	0.00%	100.00%
Pop-Up Establishment Host-Tier II	16.67%	83.33%	0.00%	100.00%
Pop-Up Food Establishment User-Tier II	0.00%	83.33%	16.67%	100.00%
PRIVATE SCHOOL	33.33%	52.38%	14.29%	100.00%
PUBLIC SHCOOL	66.67%	33.33%	0.00%	100.00%
REGULATED BUSINESS	0.00%	100.00%	0.00%	100.00%
REHAB CENTER	50.00%	50.00%	0.00%	100.00%
Restaurant	23.40%	57.71%	18.90%	100.00%
RESTAURANT/BAR	0.00%	100.00%	0.00%	100.00%
RESTAURANT/GROCERY STORE	100.00%	0.00%	0.00%	100.00%
RETAIL	0.00%	100.00%	0.00%	100.00%
RIVERWALK	50.00%	50.00%	0.00%	100.00%
ROOF TOP	0.00%	100.00%	0.00%	100.00%
ROOF TOPS	0.00%	100.00%	0.00%	100.00%
ROOFTOP	0.00%	77.78%	22.22%	100.00%
ROOFTOPS	4.35%	82.61%	13.04%	100.00%
School	24.33%	65.14%	10.53%	100.00%
SENIOR DAY CARE	100.00%	0.00%	0.00%	100.00%
Shared Kitchen	21.54%	70.77%	7.69%	100.00%
Shared Kitchen Supplemental	0.00%	50.00%	50.00%	100.00%
Shared Kitchen User (Long Term)	4.93%	82.39%	12.68%	100.00%
Shared Kitchen User (Short Term)	50.00%	50.00%	0.00%	100.00%
Shelter	8.33%	91.67%	0.00%	100.00%
Special Event	16.98%	71.70%	11.32%	100.00%
STADIUM	42.86%	0.00%	57.14%	100.00%
store	0.00%	100.00%	0.00%	100.00%
SUIT STORE	50.00%	50.00%	0.00%	100.00%
SUPPORTIVE LIVING	33.33%	33.33%	33.33%	100.00%
TAVERN	13.64%	68.18%	18.18%	100.00%
TEACHING SCHOOL	0.00%	100.00%	0.00%	100.00%
THC INFUSED BAKERY	100.00%	0.00%	0.00%	100.00%
THEATER	50.00%	0.00%	50.00%	100.00%
THEATRE	100.00%	0.00%	0.00%	100.00%
UNIVERSITY CAFETERIA	33.33%	33.33%	33.33%	100.00%
VENDING COMMISSARY	50.00%	50.00%	0.00%	100.00%
VFW HALL	100.00%	0.00%	0.00%	100.00%
WAREHOUSE	0.00%	100.00%	0.00%	100.00%
Wholesale	25.00%	75.00%	0.00%	100.00%
youth housing	0.00%	100.00%	0.00%	100.00%
(blank)	21.43%	71.43%	7.14%	100.00%
Grand Total	23.01%	60.28%	16.71%	100.00%
```

## My finding
From January 2, 2024 through November 20, 2026, among Chicago Canvass and License inspections marked Fail, Pass, or Pass w/ Conditions, restaurants recorded the highest number of failures of any facility type, with 4,495 failures out of 19,211 restaurant inspections (23.4%).

## What this data cannot show
The data cannot show how many staff hours inspections take by facility type, so the number of failures alone does not tell the manager how many extra inspectors to assign.

## What I checked
I expected 28,377 inspection records after applying my filters, and my check pivot matched that count. D4 checked whether the failed inspection count, total inspection count, and failure rate in my finding matched my pivot tables. I then revised my finding to include the date range, inspection types, and results included in the counts.

## Number trail
See [analysis/number-trail.md](https://github.com/annagibson865-lang/gmba634-term-project/blob/main/analysis/number-trail.md)
