## Data Contract
Each row in the final dataset represents one Canadian province for one calendar month.

### Final Variables

The final dataset will contain the following variables:

- province_code  
- province_name  
- year  
- month  

**Labour Market**
- unemployment_rate  
- employment_rate  
- participation_rate  

**Prices**
- cpi  
- cpi_yoy  

**Demographics**
- population

### Validation Rules

The following conditions must be met for the data to be considered valid:

- Each (province, year, month) combination must be unique
- `year` must be between 2000 and the current year
- `month` must be between 1 and 12
- `province_code` must be a valid Canadian province or territory code
- Labour market rates must be between 0 and 100
- CPI values must be greater than zero
- Population must be greater than zero

## Data Sources

- Labour Force Survey (monthly, provincial): StatCan Table 14-10-0287-03
- CPI (monthly, provincial): StatCan Table 18-10-0004-01 (compute YoY internally)
- Population (quarterly, provincial): StatCan Table 17-10-0009-01 (convert to monthly via carry-forward within quarter)
