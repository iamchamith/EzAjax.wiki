## EzAjax File 

/// <reference path="jquery.d.ts" />
 
`module Ajax {`

    `export enum webMethod {`
        `Get = 0,`
        `Post = 1`
    `}`

    `export class apiConnector {`

        `callservice(url: string, data: any, method: webMethod): JQueryDeferred<any> {`
            `var dfd = jQuery.Deferred();`
            `$.ajax({`
                `url: url,`
                `method: (method == Ajax.webMethod.Get)?"GET":"POST",`
                `contentType: "application/json; charset=utf-8",`
                `data: (method == webMethod.Get) ? data : JSON.stringify(data),`
                `dataType: "json",`
                `cache: false,`
                `success: function (data) {`
                    `var value = data;`
                    `dfd.resolve(value);`
                `},`
                `error: function (xhr, textStatus, errorThrown) {`
                    `console.log(textStatus);`
                    `dfd.reject();`
                `}`
            `});`
            `return dfd;`
        `}`
    `}`
`}`

/////////////////////////
## Usage

### for GET
` new Ajax.apiConnector().callservice("persons.json", null, Ajax.webMethod.Get).done(function (e) {`
        `console.log(e);`
      
    `});`

### for POST
` new Ajax.apiConnector().callservice("persons.json", null, Ajax.webMethod.Post).done(function (e) {`
        `console.log(e);`
      
    `});`

### for POST/GET with values
 `new Ajax.apiConnector().callservice("persons.json", {name:'chamith',address:'sri lanka'}, Ajax.webMethod.Post).done(function (e) {`
        `console.log(e);`
      
    `});`

