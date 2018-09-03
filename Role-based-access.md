_**Access Permissions**_

We will have AccessPermissions created in the admin panel (cpanel.easygaadi.com) . These AccessPermissions are assigned with create, read, update and delete(CRUD) operations to the menus available in the UI(ERP module). An AccessPermissions can have access to more than one menu(Drivers, Trucks, Trips etc)

The AccessPermissions schema will look like this 
`id:string`
`name:string -- example value 'Driver Access'`
`permissions:array -- ex [{'menu':'Drivers','access':'T,T,T,F'},{'menu':'Trucks','access':'T,F,T,T'}]`

In the above the permissions array is describing that the role will have Add,Read,Update access for Drivers menu and Add,Update and Delete access to the Trucks menu.

_**Assigning AccessPermissions to the user**_

The AccessPermissions are intern assigned to users. A user can be assigned with more than one AccessPermission. In the user edit screen we need to be able add/delete AccessPermissions for the user. The user schema will have a new field 'userPermissions' which will have list of AccessPermission ids added to the user.

When the user logged we have to consolidate the permissions from all the AccessPermissions assigned to the user. Please change loginApi.js to do this.


_**UI Changes**_

The menus displayed in the ERP app should use a custom directive to check if the user has access to the menu.