# Vizualizing survey data

## From for to .map

from

```js
const tempArr

for (let i of dataset) {
  // manipulate data
  tempArr.push(i);
}

return tempArr
```

to

```js
dataset.map((i) => {
  // manipulate data
  return i;
});
```

## Regex

A regex of Regular expression is a pattern that can be used to match character combinations inside a string,
for example this can be used to match, replace or search for characters inside a string

`/pattern/mofifier`

### Patterns

## Modifiers

- **i** case insensitive
- **g** global match, matches all characters inside a string instead of only the first one

## Code iterations

### First iteration using a for of loop

```js
app.get('/', (req, res) => {
  const response = [];

  for (const i of dataset) {
    response.push(i.huisDieren);
    let value = i.oogKleur.trim().toLowerCase();

    // remove spaces
    if (value.includes(' ')) {
      value = value.replace(/ /g, '');
    }

    // convert rgb to hex
    if (value.includes('rgb')) {
      console.log(value);
      value = value.replace(/\./g, ',');
      value = value.replace(/[a-z\(\)]/g, '');
      value = value.split(',', 3);

      // make sure value is inside valid range
      value.forEach((el) => (el = Math.min(255, Math.max(0, el))));

      let j = 0;
      for (let i of value) {
        i = (+i).toString(16);
        i = i.length == 1 ? `0${i}` : `${i}`;
        value[j] = i;
        j++;
      }

      value = `#${value.join('')}`;
      console.log(value);
    }

    response.push(value);
  }

  res.json(response);
});
```

The code is quite long and isn't well documented it also contains a for loop which could be replaced using _map_

### 1st reformat

```js
function convertToHex(dataset, value) {
  return dataset.map((val) => {
    // normalize values
    let color = val[value].trim().toLowerCase().replace(/ /g, '');

    // test is hex value is already valid
    if (color.match(/^#[a-f0-9]{6}$/i)) {
      return color;
    }

    // convert rgb to hex
    if (color.includes('rgb')) {
      // remove unnecessary symbols
      color = color.replace(/\./g, ',').replace(/[a-z\(\)]/g, '');
      // convert values to array
      color = color.split(',', 3);

      // make sure value is inside valid range
      color.map((el) => (el = Math.min(255, Math.max(0, el))));

      // this has to be in a for loop for some reason
      for (let i = 0; i < color.length; i++) {
        color[i] = (+color[i]).toString(16).padStart(2, '0');
      }

      // create hex value
      color = `#${color.join('')}`;
    }
    return color;
  });
}
```

In this refactor I put the code inside its own function and use the parameters to select a certain column inside the dataset. This allows the function to be used for multiple column containing colors.
I also compacted the function by chaining some of the operators.

### 2nd reformat

```js
/**
 * Normalize all colors inside a dataset to hex colors
 * @param {array} dataset - Array containing dataset columns
 * @param {string} value - The name of the value you want from the dataset
 * @return {array} array containing normalized hex colors
 */
function convertToHex(dataset, value) {
  return dataset.map((val) => {
    // normalize values
    let color = val[value].trim().toLowerCase().replace(/ /g, '');

    // test if hex is already valid
    if (color.match(/^#[a-f0-9]{6}$/i)) {
      return color;
    }

    // convert rgb to hex
    if (color.includes('rgb')) {
      // remove unnecessary symbols
      color = color.replace(/\./g, ',').replace(/[a-z\(\)]/g, '');
      // convert values to array
      color = color.split(',', 3);

      // make sure value is inside valid range
      color.map((el) => (el = Math.min(255, Math.max(0, el))));

      // this has to be in a for loop for some reason
      for (let i = 0; i < color.length; i++) {
        color[i] = (+color[i]).toString(16).padStart(2, '0');
      }

      // create hex value
      color = `#${color.join('')}`;
    }

    // convert named color to hex
    const eyeColors = {
      blauw: '#0000ff',
      bruin: '#a52a2a',
      grijs: '#808080',
      groen: '#008000',
      lichtblauw: '#add8e6',
      rood: '#ff0000',
    };

    if (eyeColors[color]) {
      return eyeColors[color];
    }

    // try prefixing hex values without #
    if (color[0] != '#') {
      console.log(color);
    }

    // check if hex is still valid after converting else undefined
    if (!color.match(/^#[a-f0-9]{6}$/i)) {
      return undefined;
    }

    return color;
  });
}
```

In this refactor I mostly added more functionality so the function can convert more colors to hex colors. I also added some better documentation using the jsDoc standard.
Furthermore values that still aren't valid after all converting will now be null/undefined and hex values that didn't contain a _#_ now will be prefixed
