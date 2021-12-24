**SetUp:**

Registry Setup :

You can configure your npm client to publish to and install from your private npm Enterprise registry by:

* Setting your company's npm Enterprise registry as your default registry (recommended)
* Using npmrc to managing multiple profiles for different registries
* Configuring scopes to point to different registries

Note- In windows .npmrc file will be inside the C:\Users\<username>.

**Setting your company's npm Enterprise registry as your default registry**
>npm config set registry https://registry.your-registry.npme.io/

**Using npmrc to managing multiple profiles for different registries**

Install npmrc
>npm i npmrc -g

After this you can create differenet-2 profile based on registry.
Like ->npmrc -c profile-name
> npmrc -c work

and set the registry

>npm config set registry https://registry.your-registry.npme.io/

then create another profile:

>npmrc -c profile-name

and set the registry like

>npm config set registry https://registry.npmjs.org/

Now if you want to switch in between you can use below command and that profile will be active:
>npmrc profile-name

There is another way also using scope
>npm login --scope=@company-scope --registry=https://registry.company-registry.npme.io/

***

**To generate component using angluar cli**

> ng g c component-name -it -is

above command will generate the component dir with all the three file included

* template file
* style file
* typeScript file

> -it : inline template

> c : component

> g : global

> -is : inline style
 
***

**Angular CLI Setup **

>> npm install -g @angular/cli
or 
>> npm i -g @angular/cli
