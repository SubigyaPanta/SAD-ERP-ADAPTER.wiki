
    from UserAuthentication import UserAuthentication

    // 'reshma and 123450 is the 'name of employee' and his 'identification number'
    user = UserAuthentication('Reshma', 123450 )
    user.setUrl( odoo host url)
    user.setUsername( odoo username )
    user.setPassword( odoo password )
    print user.authenticateUser()
