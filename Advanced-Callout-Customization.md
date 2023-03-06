If you are willing to edit Callout Manager's `data.json` file directly, callouts can be customized in ways that are not possible through the Callout Manager settings GUI.

> ℹ️ **Note:**  
> If a callout is manually customized, it will no longer be editable through the GUI.  
> This is to ensure that any advanced settings or changes will not be accidentally lost.

For a small example of how this may be used, you can make a `see` callout that closes its eye under dark mode:

```diff
   {
#    ...
     "callouts": {
#      "custom": ...
       "settings": {
+        "see": [
+          {
+            "changes": {
+              "icon": "lucide-eye",
+            }
+          }
+          { 
+            "condition": {"colorScheme": "dark"},
+            "changes": {
+              "color": "0, 0, 0",
+              "icon": "lucide-eye-off",
+            }
+          }
+        ]
       }
     }
   }
```

## Conditions

A condition is described using a small domain-specific language encoded as JSON objects, in which the object contains a single property describing the condition predicate. In the absence of a condition predicate (i.e. undefined), it will always hold true. There are four types of conditions supported as of Callout Manager 1.0.0:

- `colorScheme`: `"dark"` | `"light"`  
  True when the Obsidian app is using the same base color scheme as described by the predicate value.

- `theme`: `"<theme ID>"`  
  True when the current Obsidian theme is equal to the predicate value.

- `and`: `[<condition>, <...>]`  
  True when *all of* the conditions within the predicate value array hold true.

- `or`: `[<condition>, <...>]`  
  True when *any of* the conditions within the predicate value array hold true.

### Combining Conditions

Using `and` or `or` conditions, it is possible to configure callouts under specific scenarios. In the following example, the settings for the `quote` callout will only be applied when using either the `Things` or `Minimal` theme, and only when in dark mode.

```jsonc
   {
//   ...
     "callouts": {
//     ...
       "settings": {
         "quote": [{
           "condition":
             { "and": [
               { "or": [{ "theme": "Things" }, { "theme": "Minimal" }] },
               { "colorScheme": "dark" }
             ]
           },
           "changes": {
             "color": "192, 192, 215"
           }
         }]
       }
     }
   }
```

## Changes

The other aspect to customizing conditions is making changes to the callout. The changes will be converted into CSS and applied to Obsidian if and only if the associated condition holds true.

Two properties may be changed as of Callout Manager 1.0.0:

- `color`: `"<red>, <green>, <blue>"`  
  The callout color, represented as a comma-delimited RGB color tuple ranging from 0 to 255.

- `icon`: `<icon ID>`  
  The callout icon. This must be one of the icon IDs registered in Obsidian.

## Precedence

Callout customizations are converted into CSS properties in the order they appear inside the callout `settings` array, and wrapped in a selector for the specific callout type. In essence, customizations that are specified last take priority over those that are specified before them.
