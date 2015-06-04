Asynchronous activates can be used to perform multiple activates at the same time or to execute time-intensive operations while the activate is running.  To activate asynchronously, simply add the asynchronous() method to the qualification:

    mUser.buildQual( _.User.ID = 1 ).asynchronous.activate

The activate will return immediately.  The view will block and wait for the activate to finish the first time it is used.  For example, to activate two OIs at the same time:

    // Starts an activate but returns immediately.  The activate will take place in a background thread.
    val mUser1 = VIEW basedOn "mUser"
    mUser1.buildQual( _.User.ID = 1 ).asynchronous.activate

    // Starts another activate on mUser but returns immediately.
    val mUser2 = VIEW basedOn "mUser"
    mUser2.buildQual( _.User.ID = 2 ).asynchronous.activate

    // Following blocks until mUser1 finishes activating.
    println( "mUser1.User.ID = " + mUser1.User.ID.toString )

### When To Use Asynchronous Activates
Use asynchronously whenever you want to activate multiple OIs at the same time or when there is some time-intensive logic that can be executed while the activate is running.

### When Not To Use Asynchronous Activates
There is a small amount of overhead in processing the activate in a background thread so don't use it unless you are taking advantage of the asynchronous activate by doing other work.