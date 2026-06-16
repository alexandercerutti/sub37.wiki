Of course, a subtitle system could not be considered one without a structure to which cues of several formats could be converted into.

The issue is exactly that: supporting several formats of subtitles requires a solid central point to rely on to perform several operations. So, here are the `CueNode`s.

`CueNode` is a data structure, and a class, thought to support the most common features of the subtitles world, starting with WebVTT but without leaving on the side other formats. So, the aim was to create a complete but flexible structure to which adapters could convert.

`CueNode`s will get inserted inside an IBT (Interval Binary Tree, as we discussed in the previous page), one tree per track.

It is composed of the following properties, plus some methods/getters/setters that are not that important at the moment:

```typescript
class CueNode {
	public startTime: number;
	public endTime: number;
	public id: string;
	public content: string;
	public renderingModifiers?: RenderingModifiers;
	public entities?: Entity.GenericEntity[];
	public region?: Region;
}
```

So, in addition to `startTime`, `endTime`, and `content`, we have some more properties, with a defined interface, each one with a specific role.

## Entities

Entities are whatever is part of the content but **is not the content**. Let's say, a "meta-content".

Might be counterintuitive, but that's it. If you have some tags, like WebVTT's `<v Fred>` tag or some `<b>`s / `<i>`s, these will be belonging to Entities. They can describe Styles, certain tags, animations and so on. Regions can have them as well.

Styles get usually associated with the tags or might create new tags.

<div align="center">
<img alt="entities" src="https://user-images.githubusercontent.com/5442545/222257875-4ed62085-2e4f-4a14-81c1-0293a7545c51.svg" width="1000px">
</div>

## Bring Your Own X

To allow for being dynamic enough, `CueNode` introduces the support to some properties such as every adapter can set their own by just being compliant with the contract. Such systems are commonly called `Bring You Own X`.

It is the case of `Region` and `RenderingModifiers`.

### `Region`

Most of the subtitle standards and format run on the concept of Regions. They are the boxes that contain the text and allow the text to be moved on the viewport by coordinates or define, for example, up to many lines to show at the same time, perhaps achieving the Roll-up effect.

Sub37 adopts the "Bring your own" Region model. Each adapter can define its own as long as it respects the provided protocol. `@sub37/captions-renderer` will handle all the cues as they are in regions and will style them according to the protocol, instead of using different styles for Region-boxed cues and non-boxed cues.

The protocol is described here below. The `id` is needed for association with the region id contained inside `RenderingModifiers`. The other properties can be getters and used just as an access point to the final value. Also, adapters could use this structure and add their own properties so they can perform calculations in a private manner.

```typescript
export interface Region {
	id: string;
	width: number;
	lines: number;

	/**
	 * Allows each parser how to express
	 * the position of the region.
	 */

	getOrigin(): [x: number | string, y: number | string];

	/**
	 * Allows each parser how to express
	 * the position of the region based on runtime data
	 *
	 * @param viewportWidth
	 * @param viewportHeight
	 */

	getOrigin(
		viewportWidth: number,
		viewportHeight: number,
	): [x: number | string, y: number | string];
}
```

### `RenderingModifiers`

`RenderingModifiers` are a set of properties that will change how a cue will get rendered. It might be its text alignment, its width, and its position in its _cuebox_ (which, in `@sub37/captions-renderer` is equivalent to the region box).

For example, in the case of WebVTT, the track might author a `position:60%,line-right` for a cue. This means that the cue should be aligned on 60% on its right side. This means that its _cuebox_'s `width` will be 60%. In the case of `position:30%,line-left`, the cue should be placed at 30% on its left side. This means that there will be a left offset of the _cuebox_ of 30% and then the cue, whatever will it be its `width`.

So, `RenderingModifiers` allow, by being compliant with this interface, to change how the cue and its box will actually show up.

It is described below. `id` should be a predictable and generated id that adapters should implement, such as two cues with the same final most important properties will have the same `id`. This will allow `@sub37/captions-renderer` to create a different region for a set of cues with different rendering modifiers.

```typescript
interface RenderingModifiers {
	/**
	 * A unique id that uses the required props
	 * to allow us comparing two RenderingModifiers
	 * with some common properties, e.g. regionIdentifier
	 */
	id: number;
	width: number;
	leftOffset: number;
	textAlignment: "start" | "left" | "center" | "right" | "end";
	regionIdentifier?: string;
}
```