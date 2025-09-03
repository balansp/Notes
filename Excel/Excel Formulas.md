# EXCEL FORMULAS

### Hours To Story Points

`=IF(F2="", "", 
   IF(F2<=4, 1,
   IF(F2<=8, 2,
   IF(F2<=12, 3,
   IF(F2<=16, 5,
   IF(F2<=24, 13,
   21))))))`


### Days Remaining
`=DATE(2025,9,20)-TODAY()`
