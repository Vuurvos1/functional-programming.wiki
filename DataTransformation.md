# Data Transformations

## Getting columns

Using this function you can select specific data from a dataset using an array. The function will return an array containing an object containing the selected values.

```js
/**
 * Get multiple columns out of a dataset
 * @param {array} dataset - Array containing dataset
 * @param {array} columns - Array containing the names of the columns you want
 * @return {array} array containing values from the selected column
 */
const getColumns = (dataset, columns) => {
  return dataset.map((value) => {
    const data = {};

    for (let i = 0; i < columns.length; i++) {
      data[columns[i]] = value[columns[i]];
    }

    return data;
  });
};
```

## Linking datasets

This functions will return a location when given a certain area id. In many of the RDW datasets, you might want the location of a given parking garage but often you can only find the area id and not an actual latitude and longitude coordinates. This function is here to solve that problem.

```js
/**
 * Get locations coordinates from a given areaId
 * @param {array} dataset - Array containing dataset columns
 * @return {array} Object array containing areaId, Location and garage capacity
 */
const getLocationByAreaId = (dataset) => {
  const filePath = 'output/geoParkeerGarages.json';
  const locationData = require(`./../${filePath}`);

  // use reduce instead of map to prevent undefined values
  return locationData.reduce((result, value) => {
    const temp = dataset.find((element) => {
      return element.areaid == value.areaid;
    });

    if (temp) {
      const obj = {
        areaid: value.areaid,
        location: [value.location.latitude, value.location.longitude],
        capacity: temp.capacity,
      };

      result.push(obj);
    } else {
      // error, no match was found
    }
    return result;
  }, []);
};
```

For now, this function only get the geolocation from a given area id. I am thinking about abstracting and generalizing this function where there will be two dataset inputs and a key which you want to link the two datasets with this function will then return a new dataset.
