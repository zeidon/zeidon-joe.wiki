Caching in Zeidon is usually done by naming a view that references an OI.  A named view will not be dropped until its task is dropped so this effectively caches the OI.  There are a couple of different ways that caching can be applied with Zeidon.

### Use Caching As Part Of Activation
The simplest caching is to specify the view name as part of qualification.  This example caches mUser by ID for the task:

    val id = 10
    val mUser = new View( task ) basedOn "mUser"
    mUser.buildQual( _.User.ID = id ).cachedAs( "mUser" + id ).activate

The first time this code is called the OI will be activated and given a name.  All subsequent times the statement will find the original view by name and return it.