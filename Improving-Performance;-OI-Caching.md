Caching in Zeidon is usually done by naming a view that references an OI.  A named view will not be dropped until its task is dropped so this effectively caches the OI.  There are a couple of different ways that caching can be applied with Zeidon.

### Cache at Task Level Using Qualification
The simplest caching is to specify the view name as part of qualification simply by adding cachedAs(...) to the qualfication.  This example caches mUser by ID for the task:

    val id = 10
    val mUser = new View( task ) basedOn "mUser"
    mUser.buildQual( _.User.ID = id ).cachedAs( "mUser" + id ).activate

The first time this code is called the OI will be activated and given a name.  All subsequent times the statement will find the original view by name and return it.  The OI is cached at the task level, meaning that other tasks will need to activate their own OI.  When the task drops, so does the cached OI.

### Cache manually
The above code is the same as the following:

    def loadUser( task: Task, id: Int ) = {
      task.synchronized {
        val name = "mUser" + id
        val mUser = task.getView( name )
        if ( mUser.isNull ) {
          mUser basedOn "mUser"
          mUser.buildQual( _.User.ID = id ).activate
          mUser.name( name )
        }
        mUser
      }
    }
    
    val mUser = loadUser( task, 10 )

### Cache at System Level
To create a global cache, use the system task to store the OI and name.  This can be done with:

    val id = 10
    val mUser = new View( task ) basedOn "mUser"
    mUser.buildQual( _.User.ID = id ).systemCachedAs( "mUser" + id ).activate.newView

This cache will be used by all other tasks and will stay in memory for the life of the Object Engine (or until the name is explicitly dropped).  Note that the activate will return the same view; if the cached OI is intended to be use by multiple threads at the same time then create a local copy of the view by calling newView().
### Reloading the Cache
To reload a cached OI, simply drop the name or view.  This can be done programmatically, with the Object Browser, or via JMX.  To drop programmatically:

    task.dropViewName( "mUser" + id )

