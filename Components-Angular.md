# Promesas Por Categoria

``` typescript

import { Component, OnInit } from '@angular/core';
import { PromesasPorCategoriaService} from '../../services/PromesasPorCategoria.service';
import { promesasXCategoria } from 'src/app/models/promesasXCa.model';

@Component({
  selector: 'app-PromesasXCategoria',
  templateUrl: './PromesasXCategoria.component.html',
  styleUrls: ['./PromesasXCategoria.component.scss'],
  providers: [PromesasPorCategoriaService]
})
export class PromesasXCategoriaComponent implements OnInit {
  public basic: boolean = false;
  public PromesasXCa: promesasXCategoria ;
  constructor(public _promesasXCategoriaService: PromesasPorCategoriaService) {
   this.PromesasXCa = new promesasXCa("");
 }

  ngOnInit() {
  }

  postPromesaXCategoria(){
    this._promesasXCategoriaService.postPromesaPorCategoria(this.PromesasXCa).subscribe(
      response=>{
        console.log(response)
      }
    )
  }


}


```


``` html
<button class="btn btn-outline"  (click)="basic = true">Regular</button>
<clr-modal [(clrModalOpen)]="basic" >
    <h3 class="modal-title">I have a nice title</h3>
    <div class="modal-body" >
      <form clrForm #formPostPromesa="ngForm" (ngSubmit)="postPromesaXCategoria()">
        <clr-input-container>
            <label>Codigo</label>
            <input clrInput type="text" #categoria="ngModel" name="categoria" [(ngModel)]="PromesasXCa.categoria" />
        </clr-input-container>
       
      <button type="submit" class="btn btn-primary">Ok</button>
    </form>                   
  
    </div>
    <div class="modal-footer">
        <button type="button" class="btn btn-outline" >Cancel</button>
        <button type="button" class="btn btn-primary" (click)="basic = false">Ok</button>
    </div>
  </clr-modal>

```