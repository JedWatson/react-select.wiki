```js
{
  control: (styles: {}) => ({
    ...styles,
    minHeight: '34px',
    display: 'flex'
  }),
  clearIndicator: (styles: {}) => ({
    ...styles,
    padding: '2px 8px',
  }),
  dropdownIndicator: (styles: {}) => ({
    ...styles,
    padding: '2px 8px',
  }),
  loadingIndicator: (styles: {}) => ({
    ...styles,
    padding: '2px 8px',
  }),
  menu: (styles: {}) => ({
    ...styles,
    zIndex: 3, // Without this menu will be overlapped by other fields
  }),
};
```