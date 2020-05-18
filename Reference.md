

References implement some kind of structural hierarchy. This hierarchy is transparent to a lookup, this means that the code which does the lookup isn't aware that a hierachy was traversed.<br />
This allows for decoupling, overriding, etc.
# Referencing
references of objects have to be followed
we call it "structural parents"
ex:
>       hierarchy: A has B as structural parent    aa is a instance of A, aa has bb as stuctural parent
>       A
>       |
>       V
>       B

to resolve aa.x we have to<br />
* look in aa for x, if not found ->
    * traverse to parent -> look in bb for x
see http://flarelang.sourceforge.net/elements.html#parenting for the idea

