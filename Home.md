# ZICA.js API
<!--- API BEGIN --->

## Classes

* [ZICA](#ZICA)
	* [GameRunner](#GameRunner)
	* [Scene](#Scene)
	* [Entity](#Entity)
	* [Vector2d](#Vector2d)
	
	
<a name="GameRunner"></a>

## GameRunner

**Kind**: global class  

* [GameRunner](#GameRunner)
    * [new GameRunner([params])](#new_GameRunner_new)
    * [.name](#GameRunner+name) : <code>String</code>
	* [.version](#GameRunner+version) : <code>String</code>
	* [.description](#GameRunner+description) : <code>String</code>
	* [.icon](#GameRunner+icon) : <code>String</code>
	* [.logo](#GameRunner+logo) : <code>String</code>
	* [.width](#GameRunner+width) : <code>Number</code>
	* [.height](#GameRunner+height) : <code>Number</code>
	* [.autoSize](#GameRunner+autoSize) : <code>Boolean</code>
	* [.autoResize](#GameRunner+autoResize) : <code>Boolean</code>
	* [.pointerLock](#GameRunner+pointerLock) : <code>Boolean</code>
	* [.fullScreen](#GameRunner+fullScreen) : <code>Boolean</code>
	
	* [.scene](#GameRunner+scene) : [<code>Scene</code>](#Scene)
	* [.assets](#GameRunner+assets) : <code>Object</code>
	* [.variables](#GameRunner+variables) : <code>Object</code>
	* [.scenes](#GameRunner+scenes) : <code>Array</code>
			
	* [.entityList](#GameRunner+entityList) : <code>Array</code>
	* [.state](#GameRunner+state) : <code>Number</code>
	* [.firstFrame](#GameRunner+firstFrame) : <code>Boolean</code>
	* [.controls](#GameRunner+controls) : <code>ZICA.GameRunner.Controls</code>
	* [.camera](#GameRunner+controls) : <code>ZICA.Camera</code>
	* [.canvas](#GameRunner+canvas) : <code>DOMElement</code>
	* [.Keys](#GameRunner+Keys) : <code>ZICA.Keys</code>
	
	
	* [.startApp()](#GameRunner+startApp)
	* [.startFromData(data :Object)](#GameRunner+startFromData)
	* [.startFromFile(fileName :String)](#GameRunner+startFromFile)
	* [.stop()](#GameRunner+stop)
	* [.pause(entity)](#GameRunner+addEntity)
	* [.unpause(entity)](#GameRunner+unpause)
	* [.isStopped()](#GameRunner+isStopped) ⇒ <code>Boolean</code>
	* [.isRunning()](#GameRunner+isRunning) ⇒ <code>Boolean</code>
	* [.isPaused()](#GameRunner+isPaused) ⇒ <code>Boolean</code>
	
	* [.cloneEntity(entity)](#GameRunner+cloneEntity) ⇒ [<code>Entity</code>](#Entity)
	* [.addEntity(entity)](#GameRunner+addEntity)
	* [.removeEntity(entity)](#GameRunner+removeEntity)
	* [.getEntity(index)](#GameRunner+getEntity) ⇒ [<code>Entity</code>](#Entity)
	* [.getEntityByName(name)](#GameRunner+getEntityByName) ⇒ [<code>Entity</code>](#Entity)
	* [.getEntityByUID(uid)](#GameRunner+getEntityByUID) ⇒ [<code>Entity</code>](#Entity)
	* [.getEntitiesByName(name)](#GameRunner+getEntitiesByName) ⇒ <code>Array</code>
	
	* [.addScene(scene)](#GameRunner+addScene)
	* [.removeScene(scene)](#GameRunner+removeScene)
	* [.setActiveScene(scene)](#GameRunner+setActiveScene)
	* [.getScene(index)](#GameRunner+getScene) ⇒ [<code>Scene</code>](#Scene)
	* [.getSceneByName(name)](#GameRunner+getSceneByName) ⇒ [<code>Scene</code>](#Scene)
	* [.resetScene(scene)](#GameRunner+resetScene) ⇒ [<code>Scene</code>](#Scene)
	* [.switchToScene(scene,[reset: Boolean])](#GameRunner+switchToScene)
	
	* [.setVariable(name,value)](#GameRunner+setVariable)
	* [.getVariable(name)](#GameRunner+getVariable) ⇒ <code>Any Type</code>
	* [.removeVariable(name)](#GameRunner+removeVariable)⇒ <code>Boolean</code>
	* [.hasVariable(name)](#GameRunner+hasVariable)⇒ <code>Boolean</code>
	
	* [.pointInBox(point: Object, box: Object)](#GameRunner+pointInBox)⇒ <code>Boolean</code>
	* [.boxInBox(box: Object, box: Object)](#GameRunner+boxInBox)⇒ <code>Boolean</code>
	
	* [.fullscreen()](#GameRunner+fullscreen)
	* [.switchFullscreen()](#GameRunner+switchFullscreen)
	* [.exitFullscreen()](#GameRunner+exitFullscreen)
		

<a name="new_GameRunner_new"></a>

### new GameRunner(canvas)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [canvas] | <code>DOMElement</code> |  |  |

**Example**  
```js
var canvas = document.getElementById("myCanvas");
const Game = new ZICA.GameRunner(canvas);

var scene = new ZICA.Scene();
var box  = new ZICA.Entity();
scene.addEntity(box);

Game.addScene(scene);
Game.setActiveScene(scene);
Game.startApp();
```

## Scene

**Kind**: global class  

* [Scene](#Scene)
    * [new Scene([params])](#new_Scene_new)
    * [.name](#Scene+name) : <code>String</code>
    * [.isEntity](#Scene+isScene) : <code>Boolean</code>
	* [.x](#Scene+x) : <code>Number</code>
	* [.y](#Scene+y) : <code>Number</code>
	* [.width](#Scene+width) : <code>Number</code>
	* [.height](#Scene+height) : <code>Number</code>
	* [.active](#Scene+active) : <code>Boolean</code>
	* [.gravity](#Scene+gravity) : <code>Number</code>
	
	* [.opacity](#Scene+opacity) : <code>Number</code>
	* [.drawColor](#Scene+drawColor) : <code>Boolean</code>
	* [.color](#Scene+drawImage) : <code>Color</code>
	* [.drawImage](#Scene+drawImage) : <code>Boolean</code>
	* [.aspectRatio](#Scene+aspectRatio) : <code>Boolean</code>
	* [.image](#Scene+image) : <code>String</code>
	
	* [.drawMap](#Scene+drawMap) : <code>Boolean</code>
	* [.map](#Scene+map) : <code>String</code>
	
	* [.addEntity(entity)](#Scene+addEntity)
	* [.removeEntity(entity)](#Scene+removeEntity)
	* [.getEntity(index)](#Scene+getEntity) ⇒ [<code>Entity</code>](#Entity)
	* [.getEntityByName(name)](#Scene+getEntityByName) ⇒ [<code>Entity</code>](#Entity)
	* [.getEntityByUID(uid)](#Scene+getEntityByUID) ⇒ [<code>Entity</code>](#Entity)
	* [.getEntitiesByName(name)](#Scene+getEntitiesByName) ⇒ <code>Array</code>
	
	* [.addAnimator(animator)](#Scene+addAnimator)
	* [.removeAnimator(animator)](#Scene+removeAnimator)
	* [.getAnimatorOfType(type)](#Scene+getAnimatorOfType)
	
	* [.moveCameraAt(object)](#Scene+moveCameraAt)
	* [.getCameraPostion()](#Scene+getCameraPostion) ⇒ <code>Object</code>
	

<a name="new_Scene_new"></a>
### new Scene( )

| Param | Type | Default | Description |
| --- | --- | --- | --- |

**Example**  
```js
// Creating a new scene.
var scene = new ZICA.Scene();
```
 
<a name="Scene+name"></a>

### scene.name: <code>String</code>
Defines the name of the Scene.

**Kind**: instance property of [<code>Scene</code>](#Scene) 

<a name="Scene+isScene"></a>

### scene.isScene: <code>Boolean</code>
Returns if the object instance of Scene.

**Kind**: instance property of [<code>Scene</code>](#Scene) 

<a name="Entity"></a>

## Entity

**Kind**: global class  

* [Entity](#Entity)
    * [new Entity([params])](#new_Entity_new)
    * [.name](#Entity+name) : <code>String</code>
    * [.isEntity](#Entity+isEntity) : <code>Boolean</code>
	* [.position](#Entity+position) : <code>String</code>
	* [.X](#Entity+X) : <code>Number</code>
	* [.Y](#Entity+Y) : <code>Number</code>
	* [.x](#Entity+x) : <code>Number</code>
	* [.y](#Entity+y) : <code>Number</code>
	* [.width](#Entity+width) : <code>Number</code>
	* [.height](#Entity+height) : <code>Number</code>
	* [.angle](#Entity+angle) : <code>Number</code>
	* [.visible](#Entity+visible) : <code>Boolean</code>
	* [.collides](#Entity+collides) : <code>Boolean</code>
	
	* [.opacity](#Entity+opacity) : <code>Number</code>
	* [.drawColor](#Entity+drawColor) : <code>Boolean</code>
	* [.color](#Entity+drawImage) : <code>Color</code>
	* [.drawImage](#Entity+drawImage) : <code>Boolean</code>
	* [.aspectRatio](#Entity+aspectRatio) : <code>Boolean</code>
	* [.image](#Entity+image) : <code>String</code>
	
	* [.loop](#Entity+loop) : <code>Boolean</code>
	* [.autoplay](#Entity+autoplay) : <code>Boolean</code>
	* [.muted](#Entity+muted) : <code>Boolean</code>
	* [.volume](#Entity+volume) : <code>Number</code>
	* [.audio](#Entity+audio) : <code>String</code>
	
	* [.animLoop](#Entity+animLoop) : <code>Boolean</code>
	* [.fps](#Entity+fps) : <code>Number</code>
	* [.animation](#Entity+animation) : <code>String</code>
	
	* [.text](#Entity+text) : <code>String</code>
	* [.drawText](#Entity+drawText) : <code>Boolean</code>
	* [.font](#Entity+drawText) : <code>String</code>
	* [.fontColor](#Entity+fontColor) : <code>Color</code>
	* [.fontBold](#Entity+fontBold) : <code>Boolean</code>
	* [.fontItalic](#Entity+fontItalic) : <code>Boolean</code>
	* [.textAlign](#Entity+textAlign) : <code>String</code>
	* [.verticalAlign](#Entity+verticalAlign) : <code>String</code>
	* [.lineHeight](#Entity+lineHeight) : <code>Number</code>
	
	* [.drawBorder](#Entity+drawBorder) : <code>Boolean</code>
	* [.borderColor](#Entity+borderColor) : <code>Color</code>
	* [.borderWidth](#Entity+borderWidth) : <code>Number</code>
	* [.borderStyle](#Entity+borderStyle) : <code>String</code>
	
	* [.clone()](#Entity+clone) ⇒ [<code>Entity</code>](#Entity)
	* [.remove()](#Entity+remove)
	
	* [.playAudio()](#Entity+playAudio)
	* [.pauseAudio()](#Entity+pauseAudio)
	* [.stopAudio()](#Entity+stopAudio)
	
	* [.getCenter()](#Entity+getCenter)  ⇒ <code>Object</code>
	
	* [.addAnimator(animator)](#Entity+addAnimator)
	* [.removeAnimator(animator)](#Entity+removeAnimator)
	* [.getAnimatorOfType(type)](#Entity+getAnimatorOfType)
	
	* [.createAnimation(sy, width, height, frameCount, id)](#Entity+getAnimatorOfType)  ⇒ <code>Object</code>
	* [.addAnimation(object)](#Entity+addAnimation)
	* [.removeAnimation(id)](#Entity+removeAnimation)
	* [.setAnimation(id)](#Entity+setAnimation)

<a name="new_Entity_new"></a>
### new Entity()

| Param | Type | Default | Description |
| --- | --- | --- | --- |

**Example**  
```js
// Creating a new entity.
var entity = new ZICA.Entity();
```
 
<a name="Entity+name"></a>

### entity.name: <code>String</code>
Defines the name of the Entity.

**Kind**: instance property of [<code>Entity</code>](#Entity) 

<a name="Entity+isEntity"></a>

### entity.isEntity: <code>Boolean</code>
Returns if the object instance of Entity.

**Kind**: instance property of [<code>Entity</code>](#Entity) 


<a name="Vector2d"></a>

## Vector2d

**Kind**: global class  

* [Vector2d](#Vector2d)
    * [new Vector2d([params])](#new_Vector2d_new)
    * [.X](#Vector2d+X) : <code>Number</code>
	* [.X](#Vector2d+Y) : <code>Number</code>

	* [.set(x,y)](#Vector2d+set)
	* [.clone(x,y)](#Vector2d+clone) ⇒ [<code>Vector2d</code>](#Vector2d)
	* [.add(vect2d)](#Vector2d+add) ⇒ [<code>Vector2d</code>](#Vector2d)
	* [.addToThis()](#Vector2d+addToThis)
	* [.multiplyWithVect(vect2d)](#Vector2d+multiplyWithVect) ⇒ [<code>Vector2d</code>](#Vector2d)
	* [.multiplyWithScal(scalar: Number)](#Vector2d+multiplyWithScal) ⇒ [<code>Vector2d</code>](#Vector2d)
	* [.multiplyThisWithScal(scalar: Number)](#Vector2d+multiplyThisWithScal)
	* [.getLength()](#Vector2d+getLength) ⇒ [<code>Vector2d</code>](#Vector2d)
	* [.setLength(length: Number)](#Vector2d+getLength) ⇒ [<code>Vector2d</code>](#Vector2d)
	* [.substract(vect2d)](#Vector2d+substract) ⇒ [<code>Vector2d</code>](#Vector2d)
	* [.normalize()](#Vector2d+normalize) 
	* [.equals(vect2d)](#Vector2d+equals) ⇒ <code>Boolean</code>
	* [.equalsZero()](#Vector2d+equalsZero) ⇒ <code>Boolean</code>
	* [.getDistanceTo(vect2d)](#Vector2d+getDistanceTo) ⇒  <code>Number</code>
	
	
		

<a name="new_Vector2d_new"></a>

### new Vector2d(x,y)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [X] | <code>Number</code> | 0.0 |  |
| [Y] | <code>Number</code> | 0.0 |  |

**Example**  
```js
var vec1 = ZICA.Vector2d(0,0);
var vec2 = ZICA.Vector2d(100,100);

var distance = vec1.getDistanceTo(vec2);
```