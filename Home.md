### If Set SICN to blank is "Y"
`Certificate Flag `

`=iif(Fields!certificate_flg.Value Like "*N", Space(2), Fields!certificate_flg.Value)`

***

### If Export Weekend Count is "Y" Weekend Count 
`=iif(Fields!weekend_count.Value = "00", Space(2), Fields!weekend_count.Value) `

***

### If Export Sunday Count is "Y"  Weekend Count 
=SPACE(2)   
`Shift No =RIGHT("00" & CStr(CInt(Fields!weekend_sunday_count.Value)), 2)` 

***

### If Frontier Export Employee Cost Centre Split is "Y"  Cost Centre 
`=LEFT(Fields!cost_centre_external_ref.Value,3)   `
`Job Number =RIGHT(Fields!cost_centre_external_ref.Value,2) `

***

### If Export Frontier - Shift Count as Weekend Count is "Y" Weekend Count 
`=RIGHT("00" & CStr(Min(Fields!weekend_count.Value)), 2) `

***

### If Export Frontier - Shift Count as Weekend Count is "Y" Weekend Count 
`=RIGHT("00" & CStr(Min(Fields!weekend_count.Value)), 2) `

***

### If Export Frontier - Shift Count as Shift No is "Y"  Shift No 
`=RIGHT(Fields!number_of_shifts.Value, 2)   `
`No of shifts =SPACE(5) `

***

### If Export Area Payroll Ref as Cost Centre is "Y" Cost Centre 
`=Fields!area_ref.Value `

***

### If Export Frontier - Cost Centre at Field Number 14 is "Y" (Default is N) Cost Centre (Column 14) 
`=MID(Fields!cost_centre.Value,1,4) `

***

### If Export Frontier - Cost Centre at Field Number 35 is "N" (Default is Y) Cost Centre (Column 35) 
`=SPACE(10)   `

***

### If Export - Exclude rates (i.e. set rate to blank) is "Y"  Rate 
`=SPACE(9)  ` 

***

### If Frontier Export Clear Rate If Not LVLD is "Y" Rate 
`=iif(Fields!allowance_code.Value <> "LVLD",Space(9),Fields!rate_str.Value)   `

***

### If Use End Date for Shifts Crossing Midnight is "Y" Payroll Run End Date 
`=Format(Fields!day_date_crossing_midnight.Value, "ddMMyy")  ` 

***

### If Export leave days round to the nearest integer is "Y" Leave Days 
`=iif((Fields!leave_flg.Value = "Y") `
`And (Fields!transaction_type_id.Value <> 1) `
`And (Fields!transaction_category_id.Value = 1 `
`Or  FieldsOr Fields!transaction_category_id.Value = 7 `
`Or Fields!transaction_category_id.Value = 8 `
`Or Fields!transaction_category_id.Value   = 1002), `
`RIGHT("00000" & CStr(Round(Fields!leave_day.Value) * {multiplier}),5),SPACE(5))`
`{multiplier} is the value that the leave days `
`are multiplied against for example: 1, 100`

***

### If Export - Exclude leave days is "Y" 
`Leave Days =SPACE(5) `


