## Leaflet小ネタ

### ポップアップを複数表示

* L.Mapをオーバーライド

L.MapはデフォルトでopenPopup時にclosePopupする処理が記述されているので、これを消去すればOK。

    L.Map = L.Map.extend({
            openPopup: function(popup) {
                //        this.closePopup();  // just comment this
                this._popup = popup;
                return this.addLayer(popup).fire('popupopen', {
                    popup: this._popup
                });
            }
    });
