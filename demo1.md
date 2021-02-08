# Demo 1

A sample tasklist to illustrate creating a PowerPoint presentation using data from `dbql` tables

# Parameters

Name        | Default Value      | Description
------------|--------------------|--------------------------------------
`startdate` | `current_date - 7` | lower bound of `DBQL` data to process
`enddate`   | `current_date - 1` | upper bound of `DBQL` data to process

# Outputs

## `stmttypes.csv`
Data file containing one row per unique statement-type value:

Column          | Description
----------------|---------------------------------------------------
`StatementType` | statement type as it appears in `dbc.dbqlogtbl`
`Freq`          | Number of statements by statement type
`TotCPU`        | Total CPU time consumed by statement type
`TotIO`         | Totoal number IOs issued by statement type

## `demo_dbql.pptx`
Presentation containing bar charts built using information from `stmttypes.csv`
1. **Statement type frequency**: Number of statements by statement type
1. **CPU by statement type**: Total CPU time consumed by statement type
1. **IO by statement type**: Total number IOs issued by statement type
