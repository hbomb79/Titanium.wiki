# Class System API

`Titanium` is a global API loaded when the class system is, it works closely with the class system to help when carrying out repetitive or common tasks.

## Methods
#### getGetterName( `string` property )
Returns the name of the getter for 'property'.

#### getSetterName( `string` property )
Returns the name of the setter for 'property'.

#### getClass( `string` name )
Returns the class 'name' if loaded, else `nil`

#### getClasses()
Returns all loaded classes

#### isClass( target )
Returns `true` if `target` is a class, `false` otherwise

#### isInstance( target )
Returns `true` if `target` is a class instance, `false` otherwise

#### typeOf( target, `string` classType, instance )
Returns `true` if the target, or any of it's supers is type `classType`. If `instance` is supplied, the `target` must also be a class instance to return `true`

#### mixesIn( target, `string` mixin )
Returns true if `target` mixes in `mixin`

#### setClassLoader( `function` fn )
Sets the Titanium missing class loader to `fn`. This function will be called when a class needs to be found and loaded.

#### preprocess( `string` text )
Returns the preprocessed version of `text` so that it can be interpreted by Lua.

