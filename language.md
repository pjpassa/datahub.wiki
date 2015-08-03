## Sql Queries

Datahub allows the user to run sql queries.

    sqlquery;
    select * from weather
    where max_temp > 60;
    end sqlquery;

## Standard Data Manipulation

Datahub also will provide the following syntax to run simple manipulations on rows in a table.

    out celsius_temps;
    in weather;
    max_temp = max_temp - 32 * (9/5);
    min_temp = min_temp - 32 * (9/5);
    temp_range = max_temp - min_temp;
    end;

Note that the placement of the out table is still undecided.

## Potential Features

### Output Statement

* I am currently undecided about where to place the output statement.  I am considering allowing it to be placed anywhere.  Wherever it is placed will output the current table to the specified name.
* An output statement that is followed by nothing may be allowed to overwrite the current table.

### Pause Statement

* If a pause statement is hit, it will display the current table to the user and provide an option to continue.  It is primarily meant to be used before saving after a long operation.

### Start Statement

* This will allow code to be executed starting at a specific named point.  If this feature is implemented, a prompt will be exist allowing the user to name a start point.
