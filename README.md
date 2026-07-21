# `react-country-state-fields` Example

This project is an example of using the react-country-state-fields package to build country, state, and city fields that are able to detect a user's geolocation and prefill the fields without any popups. It requires a [VisitorAPI](https://www.visitorapi.com) project ID to function properly. You can create a free project or a paid project and copy the project ID to the following line in the `App.js` file.

```jsx
<VisitorAPIComponents
  projectId="{your project ID}"
  handleCountryChange={(countryObj) => setCountry(countryObj)}
  handleStateChange={(stateObj) => setState(stateObj)}
  handleCityChange={(cityObj) => setCity(cityObj)}
>
```

## What's demonstrated

- `<CountryField>`, `<StateField>`, `<CityField>` — the pre-built MUI fields
- A style-customized `<CountryField>` (no flag icon, `filled` variant, custom background)
- A completely custom, non-MUI UI built on the `react-country-state-fields/headless` hooks (`useCountryField`, `useStateField`, `useCityField`), plain `<select>`/`<input>` elements sharing state with the MUI fields above via the same `<VisitorAPIComponents>` provider

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

You will see a page with the country, state, and city fields, plus a headless (no MUI) version of the same fields further down. The fields will set to your country/state/city by default if the VisitorAPI project ID is valid. You can also manually change any of them.

## `react-country-state-fields` Package

The npm package location: [https://www.npmjs.com/package/react-country-state-fields](https://www.npmjs.com/package/react-country-state-fields)

The source code repo location: [https://github.com/visitorapi/react-country-state-fields](https://github.com/visitorapi/react-country-state-fields)
