This page describes how to select a translation. 

What you need:

 * One or more already entered original texts. Call this **document set A**.
 * One or more already entered translated texts. (Note: translated texts are original texts that correspond to another text). Call this **document set B**.
 * A translation linkage set up between **document set A** and **document set B**. These documents define the **translation id**.

What to do:
 * Produce an original text document that **transcludes** **document set A**.
 * In that document, including the transclusion **set** the conditional variable `opensiddur$translation` to the **translation id**.