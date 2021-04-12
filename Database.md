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

TODO