A [[Collection]] represents a group of [[AFNum types|Home]]. A [[Collection]] guarantees uniqueness among its elements.

## .cardinality
Returns the number of elements in this collection.

```javascript
AFNum.Collection('A1', 'B').cardinality == 2
```

## .matches(Collection) | .matches(Array)
Returns true if this collection is equal to [[Collection]]. Otherwise returns false.

```javascript
AFNum.Collection(['A1', 'B1']).matches(['B1', 'B1', 'A1']) == true
```

Can accept either a [[Collection]] or an *Array*

## .add(Array) | .add(Collection) | .add(Cell) | .add(Column) | .add(Row) | .add(Range) | .add(String)
Adds element(s) to this collection. If the parameter is an *Array* or a [[Collection]], then its elements are added to the collection.

```javascript
AFNum.Collection().add(['A1', 'A']).matches(['A1', 'A'])
```
Returns this collection.

## .remove(Array) | .remove(Collection) | .remove(Cell) | .remove(Column) | .remove(Row) | .remove(Range) | .remove(String)
Removes element(s) from this collection. If the parameter is an *Array* or a [[Collection]], then all of its elements are removed from the collection.

Returns this collection.

## .has(Array) | .has(Collection) | .has(Cell) | .has(Column) | .has(Row) | .has(Range) | .has(String)
Returns true if all the element(s) are in this collection. Returns false otherwise.

If the parameter is an *Array* or a [[Collection]], then this method returns true if all of the *Array*'s or [[Collection]]'s elements are in this collection. Otherwise, it returns false.

## .maxRow
Returns the maximum (largest index) row reached by this collection.

```javascript
AFNum.Collection(['A', 'B', 'C4']).maxRow.number == 4
```

## .maxColumn
Returns the maximum (largest index) column reached by this collection.

```javascript
AFNum.Collection(['A', 'B', 'C4']).maxColumn.string == 'C'
```
