As we were saying previously, the architecture expects some adapters to be sent to `@sub37/server`. By doing this way, we can narrow most of the features of a subtitles format to the adapter scope itself. In fact, if some features requires getting out of the adapter scope, some changes in the server and in renderer will be for sure required.

> A specific example case of what reported above are the "[metadata cues](https://www.w3.org/TR/webvtt1/#metadata-text)", a WebVTT feature that (at the moment of writing) is not supported. This feature would require some extension of CueNode or, generally speaking, of the server.

As per the current web standards, the current situation in the web media handling could still be described as a whole mess and a far-west (in the author opinion). So, to avoid further contributing to the entropy of the web itself, adapters should follow some well precise rules, built to make them safer.

### Each adapter should be a class

Each adapter must be a class, which will get instanced by `@sub37/server` when used. Each session creates a new adapter instance. By doing this way, different adapters could hold session information without polluting the module scope. Yet, this is still possible, but it will be your choice deciding whether risk into suffering by doing this.

### Each adapter should extend a base adapter

As per the title, `@sub37/server` exposes a class, `BaseAdapter` which **must** be used by every adapter. This base class will create the required methods so that, if they do not get overridden, they will end up throwing a meaningful error for adapters developers and users.

### One adapter for one format

An adapter is a single unit and, for this reason, it should be used to support only one format. This is not a strict rule, but as you will see below, each adapter owns a mime-type. You could technically support several formats under the same mime-type...

<div align="center">
   <img alt="but why?" src="https://user-images.githubusercontent.com/5442545/224495079-90529f5d-b569-4872-a78d-63106c0efd4d.gif">
</div>

### Each adapter should override base adapter required methods and properties.

There are some methods and properties that server requires to override.

1) `supportedType` static property. This property will return the mime-type of the supported format. That will be used to select the adapter when a track is passed. An adapter will be selected if the track's `mimeType` and the adapter `supportedType` will match.

The mimeType will never get changed by `@sub37/server`, but if you are concerned by this possibility, you can use a _getter_ as well.

```typescript
import { BaseAdapter } from "@sub37/server";

export class MyAdapter extends BaseAdapter {
	public static get supportedType(): string {
		return "...";
	}

	...
}
```

2) `toString` method. This override will let some errors to report a meaningful error, containing your adapter's name. An adapter will be completely rejected if `toString` is not overridden.

**Both static and instance `toString` method are required to get overridden.**

```typescript
import { BaseAdapter } from "@sub37/server";

export class MyAdapter extends BaseAdapter {
	...

	public static toString(): string {
		return "MyAdapter";
	}

	public toString(): string {
		return "MyAdapter";
	}

	...
}
```

3) `parse` instance method. This is the core of your logic. `.parse()` is the entry point of your adapter, and will be invoked when a some content is ready to be parsed. This method will receive the content passed to the tracks.

As per the content can be of several formats, for Typescript folks, the parameter is marked to be `unknown`, so that you can specify the type when overriding the `.parse()` method.

### Each `parse()` invocation always expects to receive a `ParseResult` back.

Not returning a `ParseResult` will make your parsed result getting discarded and an error getting thrown.

A `ParseResult` is a container that will expose two properties: `data`, which is an `Array<CueNode>`, and `errors`, which is an `Array<ParseError>`.

`ParseError` is an object with the following structure:

```typescript
interface ParseError {
	error: Error;
	isCritical: boolean;
	failedChunk: unknown;
}
```

`errors` will therefore contain any error that will happen during the parsing phase, whether it is critical or not.
`ParseError.prototype.error` will contain an Error instance about what happened. A critical error is expected to make the adapter to perform an early return and to have the `isCritical` flag marked as `true`. You can populate `failedChunk` to let the error carry more information about that failed.

`data` will instead contain the `CueNode` you were able to create through your parsing.

`ParseResult` (both instance and type) and `ParseError` (as type) are exposed as a property of `BaseAdapter`.

```typescript
import { BaseAdapter } from "@sub37/server";

export class MyAdapter extends BaseAdapter {
	...

	public override parse(content: unknown): BaseAdapter.ParseResult {
		/** Non critical errors **/
		const failures: BaseAdapter.ParseError[] = [];

		let result: CueNode[];

		try {
			result = attemptConvertIntoCueNodeSomehow(content);
		} catch (err: unknown) {
			/** Critical error */
			return BaseAdapter.ParseResult(undefined, [
				{
					error: new CriticalError(),
					failedChunk: "...",
					isCritical: true,
				},
			]);
		}

		return BaseAdapter.ParseResult(result, failures);
        }
    }
}
```