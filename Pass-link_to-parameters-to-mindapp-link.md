if you want to create link with parameters pass to mindapp service

`link_to article.content, '/mindapp/init?s=articles:show_comment'`

just put all the parameters at the end separated by & like so

`link_to article.content, '/mindapp/init?s=articles:show_comment&id=3&confirm=yes'`

then in your mindapp views or controller just access $xvars['p'] you will see:

    $xvars['p']['id'] = '3'
    $xvars['p']['confirm'] = 'yes'

Other initial data also keeps in $xvars, you can see them by putting

    <%= debug $xvars %>

in your mindapp view


