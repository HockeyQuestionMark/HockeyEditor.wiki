# HQMVector

Vectors are used to explain object's position, velocity, etc.

For positions, values range on the ice from:
* X: 0 to 30
* Y: 0+ (Above the ice)
* Z: 0 to 61

## Constructor
`new HQMVector(Float x, Float y, Float z)`

Creates a new vector with given x, y, z components.

## Variables
* X
* Y
* Z

## Properties

|Property    |Returns    |Description                           |Read Only?|
|------------|-----------|--------------------------------------|----------|
|Magnitude   |Float      |The length of the vector              |Yes       |
|Normalized  |HQMVector  |The same vector with a magnitude of 1 |Yes       |