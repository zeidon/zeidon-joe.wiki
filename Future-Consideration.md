This is a list of ideas that have yet to be implemented.

# Misc

### Select Sets
Functionality to create select sets from Scala on the fly.  Something like:

    val set = view.Entity.select{ _.AttribValue == "True" }
    set.each { println( _.ID } 
    someView.buildQual( _.Root.ID in set )

# Scala

# Activation

# Databases

