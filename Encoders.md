Information on the encoders used in the CryoNIRSP instrument

# Schneider ED1000

Schneider encoder is ED1000 (differential with 1000 lines). The pin out can be found in the table below. Additional information is available in the documentation folder
cn_motion_controll_documentation\schneider_electric\schneider_motor_NEMA23 [readme.txt](/andreef1981/cn_motion_control/blob/master/readme.txt)

**encoder pin**|**signal**|**delta tau pin**
:---|:---|:---
1|NC|NC
2|+5V|11
3|GND|3
4|NC|NC
5|A-|6
6|A+|14
7|B-|5
8|B+|13
9|index-(Z-)|4
10|index+ (Z+)|12

# Anaheim Automation (ENC-EC35)

The ENC-EC35 is an optical commutation encoder with 10,000 lines per rotation. The pin out can be found in the table below. Additional information is available in the documentation foldercn_motion_controll_documentation\anaheim_automation\L010856-ENC-EC3_Commutation_Encoder

**encoder pin**|**color**|**signal**|**delta tau pin**
:---|:---|:---|:---
1|yellow|A+|14
2|yellow/white|A-|6
3|blue|B+|13
4|blue/white|B-|5
5|orange|Z+|12
6|orange/white|Z-|4
7|green|U+|10
8|green/white|U-|NC
9|brown|V+|2
10|brown/white|V-|NC
11|white|W+|8
12|white/grey|W-|NC
13|red|+5V|11
14|black|GND|3
15|grey|NC|NC

