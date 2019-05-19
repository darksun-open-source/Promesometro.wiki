# Promesas Por Categoria
``` typescript
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs/';
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { Promesa } from 'src/app/models/Promesa.model';


@Injectable()
export class PromesasPorCategoriaService{

  constructor(public _http: HttpClient) { }

  postPromesaPorCategoria(promesa: Promesa): Observable<any>{
    let headers = new HttpHeaders().set('Content-Type', 'application/json')
    let params = JSON.stringify(promesa)
    return this._http.post('https://dicc5xf090.execute-api.us-east-1.amazonaws.com/dev/obtener-promesas-por-categoria ', params,{headers: headers});
  }
}
```