## Inspecting `rushing.json`

In order to get an idea of how the table will look, the fields must first be identified. Running the JSON through a [Typescript Interface Generator](https://jvilk.com/MakeTypes/), we can immediately see that 2 of the important fields have issues.

``` Typescript
export interface Players {
  "Player": string;
  "Team": string;
  "Pos": string;
  "Att": number;
  "Att/G": number;
  "Yds": number | string; // Important field
  "Avg": number;
  "Yds/G": number;
  "TD": number; // Important field
  "Lng": string | number; // Important field
  "1st": number;
  "1st%": number;
  "20+": number;
  "40+": number;
  "FUM": number;
}
```

`Yds` should always be a number, but some values are appearing as a string. This is caused by some values containing a comma, and others just appearing in quotes.

`Lng` is a field that sometimes contains a `T` indicating a touchdown was made. In order to sort this data, each string can be separated into its number value, and a new boolean `LngTD` can be created to represent the T.

## Database Specifications

Used [this JSON to SQL converter](https://www.convertjson.com/json-to-sql.htm), to find out the lengths of each field yielding the following output.

``` SQL

CREATE TABLE mytable(
   Player VARCHAR(21) NOT NULL
  ,Team   VARCHAR(3) NOT NULL
  ,Pos    VARCHAR(2) NOT NULL
  ,Att    INTEGER  NOT NULL
  ,AttG   NUMERIC(4,1) NOT NULL
  ,Yds    VARCHAR(5) NOT NULL
  ,Avg    NUMERIC(5,1) NOT NULL
  ,YdsG   NUMERIC(5,1) NOT NULL
  ,TD     INTEGER  NOT NULL
  ,Lng    VARCHAR(3) NOT NULL
  ,1st    INTEGER  NOT NULL
  ,1st    NUMERIC(4,1) NOT NULL
  ,20     INTEGER  NOT NULL
  ,40     INTEGER  NOT NULL
  ,FUM    INTEGER  NOT NULL
);

```

With this information, it is easy to identify the correct lengths for the `Player`, `Team`, and `Pos`. Fields that included decimal numbers always had a precision of 1 decimal place, I decided to use the SQL default of `NUMERIC(8,2)`  so the system could handle larger numbers. Fields that did not include any decimal places are `INTEGERS` in the database. Additionally, no field was left null.