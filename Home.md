# ZICA.js API
<!--- API BEGIN --->

## Classes

<dl>
<dt><a href="#Entity">Entity</a></dt>
<dt><a href="#Scene">Scene</a></dt>
</dl>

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
### new Entity( )

| Param | Type | Default | Description |
| --- | --- | --- | --- |

**Example**  
```js
// Creating a new entity.
var entity = new ZICA.Entity( );
```
 
<a name="Entity+name"></a>

### entity.name: <code>String</code>
Defines the name of the Entity.

**Kind**: instance property of [<code>Entity</code>](#Entity) 

<a name="Entity+isEntity"></a>

### entity.isEntity: <code>Boolean</code>
Returns if the object instance of Entity.

**Kind**: instance property of [<code>Entity</code>](#Entity) 




