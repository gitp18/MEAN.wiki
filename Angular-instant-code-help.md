**How to get the base url(domain name) in component.ts file?**
report.component.ts

import {PlatformLocation } from '@angular/common';

constructor(private platformLocation: PlatformLocation) { }


constructor(platformLocation: PlatformLocation) {

	console.log((platformLocation as any).location);

	console.log((platformLocation as any).location.href);

	console.log((platformLocation as any).location.origin);

}