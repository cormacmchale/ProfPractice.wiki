1.	Create an array variable which lists 4 objects in <b>app.component.ts</b>
	```javascript
	 public appMenu = [
	    { title: "Home", url: '/home', icon: 'home', pathMatch: 'full' },
	    { title: "Plan a Journey", url: '/journey-planner', icon: 'add', pathMatch: 'full' },
	    { title: "Map", url: '/map', icon: 'map', pathMatch: 'full' },
	    { title: "Login/Register", url: '/login', icon: 'happy', pathMatch: 'full' },
	    { title: "Manage Journies", url: '/database', icon: 'trash', pathMatch: 'full' }
	  ]
  ```
2.	in app.component.html
      
	<ion-app>
	  <ion-split-pane>  split-pane displays two components, either side by side or one on top of the othe
	    <ion-menu type="overlay"> "backdrop" effect
	      <ion-header>
		<ion-toolbar>
		  <ion-title>
		    Menu
		  </ion-title>
		</ion-toolbar>
	      </ion-header>
	      <ion-content>
		<ion-list>
		  <ion-menu-toggle auto-hide="false" *ngFor="let p of appMenu">  each element p of appMenu[] declared in app.component.ts
		    <ion-item [routerDirection]="'root'" [routerLink]="[p.url]">
		      <ion-icon slot="start" [name]="p.icon"></ion-icon>
		      <ion-label>{{p.title}} </ion-label>
		    </ion-item>
		  </ion-menu-toggle>
		</ion-list>
	      </ion-content>
	    </ion-menu>

    <ion-router-outlet main></ion-router-outlet>
  </ion-split-pane>
</ion-app>
  ```
3.	As when the application starts it automatically goes to home page, as it can be seen from app-routing.module.ts
	the following code needs to be added to home.page.html
```javascript
	<ion-header>
	  <ion-toolbar>
	    <ion-buttons slot="start"> shift all buttons to the left
	      <ion-menu-button></ion-menu-button> "hamburger button"
	    </ion-buttons>
	    <ion-title>
	      Going My Way/RideShare
	    </ion-title>
	  </ion-toolbar>
	</ion-header>
  ```