## Conventions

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

## Best Practices

### Migrating icons

```javascript
<svg
  viewBox="0 0 16 16"
  dangerouslySetInnerHTML={{__html: SVGProvider['mic-off-icon']?.documentElement?.innerHTML}}
></svg>
```

## Examples

### Refactor `element as HTMLElement`

**Knockout**

```ts
viewModel: {
  createViewModel(params: MediaButtonProps, {element}: ko.components.ComponentInfo): MediaButtonComponent {
    return new MediaButtonComponent(params, element as HTMLElement);
  }
}
```

**React**

```tsx
const MediaButton: React.FC<MediaButtonProps> = (props: MediaButtonProps) => {
  const element = useRef<HTMLElement>();
  // ...
}
```

### Refactor `ko.observable`

**Knockout**

```ts
const isPlaying = ko.observable(false);
```

**React**

```tsx
const [isPlaying, setIsPlaying] = useState<boolean>(false);
```

### Refactor `<!-- ko if -->`

**Knockout**

```html
<!-- ko if: isUploaded() -->
  <div>Uploaded</div>
<!-- /ko -->
```

**React**

```tsx
{ isUploaded() && <div>Uploaded</div> }
```

### Refactor `addEventListener` & `removeEventListener`

**Knockout**

```ts
constructor() {
  // ...
  this.mediaElement.addEventListener('playing', this.onPlay);
  this.mediaElement.addEventListener('pause', this.onPause);
}

readonly dispose = () => {
  this.mediaElement.removeEventListener('playing', this.onPlay);
  this.mediaElement.removeEventListener('pause', this.onPause);
};
```

**React**

```tsx
useEffect(() => {
  mediaElement.addEventListener('playing', onPlay);
  mediaElement.addEventListener('pause', onPause);

  return () => {
    mediaElement.removeEventListener('playing', onPlay);
    mediaElement.removeEventListener('pause', onPause);
  };
}, [mediaElement]);
```

### Refactor `css class`

**Knockout**

```html
<div class="media-button media-button-play"></div>
```

**React**

```tsx
<div className="media-button media-button-play"></div>
```

### Refactor `data-bind="css"`

**Knockout**

```html
<div class="legal-hold-dot" data-bind="css: {'legal-hold-dot--active': !isPending(), 'legal-hold-dot--interactive': isInteractive, 'legal-hold-dot--large': large}"></div>
```

**React**

```tsx
import cx from 'classnames';

// ...

<div
  className={cx('legal-hold-dot', {
    'legal-hold-dot--active': !isPending,
    'legal-hold-dot--interactive': isInteractive,
    'legal-hold-dot--large': large,
  })}
/>
```

### Refactor `data-bind="click"`

**Knockout**

```html
<div data-bind="click: onClickPlay"></div>
```

**React**

```tsx
<div onClick={onClickPlay}></div>
```

### Refactor `ko.components.register`

**Knockout**

```ts
ko.components.register('legal-hold-dot', {
  template: `
    <div>
      <!-- ko if: isPending() -->
        <pending-icon></pending-icon>
      <!-- /ko -->
      <!-- ... -->
    </div>
    `,
  viewModel: function (params): void {
    // ...
  },
});
```

**React**

```tsx
registerReactComponent<LegalHoldDotProps>('legal-hold-dot', {
  component: LegalHoldDot,
  optionalParams: ['conversation', 'isPending', 'large', 'legalHoldModal'],
  template: '<div data-bind="react: {conversation, isPending: ko.unwrap(isPending), large, legalHoldModal}"></div>',
});
```

### Refactor `Params`

- `Params` will be renamed to `Props`
- All parameters that have a value of `ko.PureComputed` or `ko.observable` will become plain properties
- Properties, which become plain properties, must be unwrapped in the `template` definition when using `registerReactComponent`
- `Props` have to be exported to be used with the `TestPage` class

**Knockout**

```ts
interface Params {
  asset: FileAsset;
  cancel?: () => void;
  large: boolean;
  pause?: () => void;
  play?: () => void;
  src: HTMLMediaElement;
  transferState: ko.PureComputed<AssetTransferState>;
  uploadProgress: ko.PureComputed<number>;
}
```

**React**

```ts
interface MediaButtonProps {
  asset: FileAsset;
  cancel?: () => void;
  large: boolean;
  pause?: () => void;
  play: () => void;
  src: HTMLMediaElement;
  transferState: AssetTransferState;
  uploadProgress: number;
}
```

### Refactor icons

**Knockout**

```html
<read-icon class="panel__action-item__icon"></read-icon>
```

**React**

```tsx
import NamedIcon from './NamedIcon';

// ...

<NamedIcon width={16} height={12} name="read-icon" />
```