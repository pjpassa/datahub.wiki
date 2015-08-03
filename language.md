## Sql queries

Datahub allows the user to run sql queries.

    sqlquery;
    select * from weather
    where max_temp > 60;
    end sqlquery;

## Standard data manipulation

Datahub also will provide the following syntax to run simple manipulations on rows in a table.

    out celsius_temps;
    in weather;
    max_temp = max_temp - 32 * (9/5);
    min_temp = min_temp - 32 * (9/5);
    temp_range = max_temp - min_temp;
    end;

Note that the placement of the out table is still undecided.

