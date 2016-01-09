Macros are the most powerful tool which distinguishes a universal remote on a raspberry pi from a standard universal remote from your electronic discounter. To improve this tool I'd suggest the following roadmap:

- extract the macro stuff to different source files to enhance modularisation and make it seperatly testable.
- allow macros to call macros to keep configuration DRY.
- introduce a mechanism to the macro engine to either process macros serial or in parallel.
- introduce state to the macro mechanism, so that one can switch between "watch DVD" and "play PS3" without turning the TV off and on.