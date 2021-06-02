**SetUp:**

Registry Setup :

You can configure your npm client to publish to and install from your private npm Enterprise registry by:

* Setting your company's npm Enterprise registry as your default registry (recommended)
* Using npmrc to managing multiple profiles for different registries
* Configuring scopes to point to different registries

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

## Questions 
**1 What is the difference between $http and $resource**

**2 What is the difference between angularJS and angular**

|                  	| Angular Js(1.X) 	| Angular Js 2.X 	|
|------------------	|-----------------	|----------------	|
| Language         	| JS              	| TS             	|
| Architecture     	| Controller      	| Component      	|
| Mobile Compliant 	| No              	| Yes            	|
| CLI              	| NO              	| Yes            	|
| Lazy Loading     	| No              	| Yes            	|
| SEO              	| NO              	| Yes            	|
| Server Side      	| NO              	| Yes            	|

**Angular 2 vs Angular 4**

| Angular 2                                                                       	| Angular 4                                                                                                                                   	|
|---------------------------------------------------------------------------------	|---------------------------------------------------------------------------------------------------------------------------------------------	|
| The code generated using Angular 2 is bigger, and the file size is also larger. 	| Angular 4.0 has reduced the bundled file size by 60%. Thus code generated is reduced which helps to accelerate the application performance. 	|
| Angular two is not backward compatible with Angular JS.                         	| Angular four is backward compatible with Angular 2 for most applications.                                                                   	|
| There is no specific no proper disapproval phases to adjust codes.              	| There will be proper disapproval phases to allow developers to adjust their code                                                            	|
| There is no animation feature offers in Angular 2.                              	| Animation features are pulled out of @angular/core and included into their package                                                          	|


**Angular 4 vs Angular 5**


| Angular 4                                                                                                                                     	| Angular 5                                                                                   	|
|-----------------------------------------------------------------------------------------------------------------------------------------------	|---------------------------------------------------------------------------------------------	|
| Support for Router ParamMap                                                                                                                   	| New Router Lifecycle Event                                                                  	|
| Dynamic Components with NgComponentOutlet                                                                                                     	| Compiler Improvements                                                                       	|
| TypeScript 2.4 with this version that functions as a JavaScript superset that can be used for optional static typing, interfaces, and classes 	| Angular 5 comes with build optimizer which is a part of the platform's command like a tool. 	|
| HTTP Request Simplified                                                                                                                       	| Optimization with HttpClient Feature                                                        	|
| Includes Animation Package                                                                                                                    	| Internationalized Date & Currency                                                           	|
