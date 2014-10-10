# Advanced completion

Tern uses JSON Type Definition to define a JavaScript framework. Tern IDE uses this information :

 * to provides completion.
 * to apply completion item.
 
Since [0.7.0](https://github.com/angelozerr/tern.java/wiki/New-and-Noteworthy-0.7.0), Tern IDE provides two settings for content assist :  

![Content Assist preferences](images/EclipseIDE_AdvancedCompletionPreferences.png)


 * **Generate anonymous function** : to generate anonymous function with well parameters when compeltion is applied for parameter which defines a function.
 * **Expand function** : to shows a compeltion item per function which defines optional parameters.
 
## Generate anonymous function
 
"**Generate anonymous function**" option which is used to generate anonymous function (if completion item has a function as parameter  when completion item is applied.

 TODO : add a preference page to enable/disable this option.

Takes a sample with `Node#addEventListener(type: string, listener: fn(e: +Event), capture: bool)`. The method `addEventListener` of the node waits a `listener` function which can be an anonymous function : 

```javascript
var elt = document.getElementById('MyId');
elt.addEventListener('click', function(e)) {
	
}, capture)
```

[browser.json](https://github.com/marijnh/tern/blob/master/defs/browser.json) JSON Type Definition, defines 'addEventListener' like this : 

```json
"addEventListener": {
        "!type": "fn(type: string, listener: fn(e: +Event), capture: bool)",
      },
 ```
Tern IDE is enable to use this listener signature, to generate automatically the anonymous function when completion item is applied.

Takes a sample. Here how Tern IDE can help you to write this JavaScript : 

```javascript
var elt = document.getElementById('MyId');
elt.addEventListener('click', function(e)) {
	
}, capture)
``` 

Open completion for methods of document : 

![Document completion](images/EclipseIDE_AdvancedCompletionOnDocument.png)

Do the same thing for elt variable :

![Elt completion](images/EclipseIDE_AdvancedCompletionOnElt.png)

Now let's see how to "**generate anonymous function**" option can help you. Select `addEventListener`. 

The completion applied, uses JSON Type Definition to generate `addEventListener` parameters and an anonymous function for `listener` parameter with a `e` parameter :   

![Apply completion](images/EclipseIDE_AdvancedCompletionApplyAddEventListener.png)

After applying completion, the first parameter `type` is selected, change it if you wish :

![Type param completion](images/EclipseIDE_AdvancedCompletionTypeParam.png)

Click on Tab to select the next parameter `e` , change it if you wish :

![Event param completion](images/EclipseIDE_AdvancedCompletionEventParam.png)

Click on Tab to select the focus inside the generated anonymous function : 

![Inside function completion](images/EclipseIDE_AdvancedCompletionInsideFunction.png)

You can use Tab to select anew parameter `type`. Click on Esc to break this mode.

Note that, tern knows that `e` variable is an Event type. You can open completion for `e` :

![Event completion](images/EclipseIDE_AdvancedCompletionEventCompletion.png)

## Expand function

With expand selected : 

![With expand completion](images/EclipseIDE_AdvancedCompletionWithExpand.png)

Without expand selected : 

![Without expand completion](images/EclipseIDE_AdvancedCompletionWithoutExpand.png)