
- Optional knockout params must be specified in `registerReactComponent` `optionalParams`
- Params need to be unwrapped in the `registerReactComponent` `template`
- Params should be unwrapped with `ko.unwrap`
- CSS should be moved into the React components where possible
- Styles should be created via the `css` prop (not the `style` property)
- CSS mixins should be moved to `Util/CSSMixin`
- `CSSMixin`s must return `CSSObject`
- Components should be `default` exported
- Component prop interfaces should be named `${ComponentName}Props`
- Component prop interfaces should be exported
- Every migrated component must have tests

### For migrating existing icons use:
```javascript
<svg
  viewBox="0 0 32 32"
  css={{
    '& > path': {
      fill: 'rgba(141, 152, 159, 0.24)',
    },
    width: [AVATAR_SIZE.LARGE, AVATAR_SIZE.X_LARGE].includes(size) ? '32px' : '60%',
  }}
  dangerouslySetInnerHTML={{__html: SVGProvider['service-icon']?.documentElement?.innerHTML}}
></svg>
```