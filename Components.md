There are many components used in this app to compliment the screens while adding to the inherent reusability of React.

# Helpers

These components are simply used as standalone instances where there is a need to simplify the code.

### Button
This component returns a button styled with global styles. It can take in multiple props:
- `callback` - The function this component should call onPress.
- `text` - The text to be rendered.
- `buttonStyle` - The style of the button if wished to be a standalone instance.
- `textStyle` - The style of the text passed in.

### Input
This component returns a globally styled input box. It takes in multiple props:
- `secure` - Boolean declaring if the text is sensitive. Defaults to false.
- `placeholder` - The string to be displayed. Defaults to empty.
- `style` - The optional styling.
- `value` - The content to be used.
- `callback` - The function to be called text change.