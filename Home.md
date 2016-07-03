## Phaser-Group

`new Group(game, parent, name, addToStage, enableBody, physicsBodyType)`

>A Group is a container for display objects including Sprites and Images.

>Groups form the logical tree structure of the display/scene graph where local transformations are applied to children. For instance, all children are also moved/rotated/scaled when the group is moved/rotated/scaled.

>In addition, Groups provides support for fast pooling and object recycling.

>Groups are also display objects and can be nested as children within other Groups.

####Extends
* PIXI.DisplayObjectContainer

####Members
* alive :boolean

>The alive property is useful for Groups that are children of other Groups and need to be included/excluded in checks like forEachAlive.

>当Group是其他Group的Child时，它的alive属性会非常有用。可以调用Group的forEachAlive方法，检查父Group中Child的alive属性是否为true，并且返回alive === true 的children数组，或者返回alive === true 的children数量。

>Default Value:true

####method
* `iterate(key, value, returnType, callback, callbackContext, args) → {any}`



