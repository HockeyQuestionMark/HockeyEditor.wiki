Vectors are used to explain object's position, velocity, etc.

For positions, values range on the ice from:
* X: 0 to 30
* Y: 0+ (above the ice)
* Z: 0 to 61

## Constructor
`new HQMVector(Float x, Float y, Float z)`

Creates a new vector with given x, y, z components.

## Variables
* X
* Y
* Z

## Static Constant Variables

| Name    | Returns                                                                        | Description                                                                       |
|---------|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Zero    | [HQMVector](https://github.com/HockeyQuestionMark/HockeyEditor/wiki/HQMVector) | A HQMVector with all components set to 0.                                         |
| Centre  | [HQMVector](https://github.com/HockeyQuestionMark/HockeyEditor/wiki/HQMVector) | A HQMVector set to the centre of the ice                                          |
| RedNet  | [HQMVector](https://github.com/HockeyQuestionMark/HockeyEditor/wiki/HQMVector) | A HQMVector set to the centre of the goal line in the red net (default position)  |
| BlueNet | [HQMVector](https://github.com/HockeyQuestionMark/HockeyEditor/wiki/HQMVector) | A HQMVector set to the centre of the goal line in the blue net (default position) |
## Properties

|Property    |Returns    |Description                           |Read Only?|
|------------|-----------|--------------------------------------|----------|
|Magnitude   |Float      |The length of the vector              |Yes       |
|Normalized  |HQMVector  |The same vector with a magnitude of 1 |Yes       |