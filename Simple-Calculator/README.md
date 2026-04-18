# Simple Calculator

A basic calculator application with a retro Windows-style design, built using HTML, CSS, and inline JavaScript.

## Features

- Basic arithmetic operations: addition (+), subtraction (-), multiplication (*), division (/)
- Clear button (C) to reset the display
- Real-time calculation using JavaScript's `eval()` function
- Responsive design with a fixed-width layout
- Retro 3D button styling with hover effects

## Technologies Used

- **HTML5**: Structure and form elements
- **CSS3**: Styling with retro 3D effects, box shadows, and hover animations
- **JavaScript (ES5)**: Inline event handlers for interactivity

## Getting Started

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge)

### Installation
1. Clone or download the repository
2. Navigate to the `Simple-Calculator` directory
3. Open `index.html` in your web browser

No additional dependencies or build tools required.

## Usage

1. **Input Numbers**: Click the number buttons (0-9) to input digits
2. **Operators**: Click operator buttons (+, -, ×, ÷) to perform operations
3. **Calculate**: Click the "=" button to compute the result
4. **Clear**: Click "C" to reset the display and start over

### Example Usage
```
Input: 7 + 8 = → Result: 15
Input: 10 - 3 = → Result: 7
Input: 4 × 5 = → Result: 20
Input: 15 ÷ 3 = → Result: 5
```

## Code Structure

### HTML (`index.html`)
- Form structure with named inputs
- Button elements with inline JavaScript event handlers
- Display input field (readonly)

### CSS (`styles.css`)
- Retro Windows-inspired styling
- 3D button effects using borders and box shadows
- Responsive centering layout
- Hover state animations

### JavaScript Implementation
JavaScript is implemented via inline `onclick` attributes:

- **Number Input**: `onclick="calculator.display.value += '7'"` (appends digit to display)
- **Operators**: `onclick="calculator.display.value += ' + '"` (appends operator with spaces)
- **Equals**: `onclick="calculator.display.value = eval(calculator.display.value)"` (evaluates expression)
- **Clear**: `onclick="calculator.display.value = ''"` (resets display)

## Design Philosophy

The calculator features a nostalgic design inspired by early Windows applications:
- Gray color palette (#424242 background, #ABABAB container)
- 3D button effects with inset shadows
- Classic border styling for depth
- Hover effects that simulate button pressing

## Limitations

- Uses `eval()` for calculation (not recommended for production)
- No advanced mathematical functions (trigonometry, logarithms, etc.)
- No memory functions (M+, MR, etc.)
- No keyboard input support
- Limited error handling for invalid expressions

## Browser Compatibility

Compatible with all modern browsers supporting:
- HTML5 form elements
- CSS3 box-shadow and border-radius
- JavaScript ES5

Tested on:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test in multiple browsers
5. Submit a pull request

## Future Enhancements

- [ ] Add keyboard support
- [ ] Implement safer calculation method (replace `eval()`)
- [ ] Add advanced mathematical functions
- [ ] Improve error handling
- [ ] Add calculation history
- [ ] Mobile-responsive design improvements