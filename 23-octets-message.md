  <table>
    <thead>
      <tr>
        <th>Byte</th>
        <th>Value</th>
        <th>Description</th>
        <th>Comment</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>1</td>
        <td>0x80</td>
        <td>Adresse de destination</td>
        <td>Chaudière</td>
      </tr>
      <tr>
        <td>2</td>
        <td>0x08</td>
        <td>Adresse de source</td>
        <td>Satellite</td>
      </tr>
      <tr>
        <td>3</td>
        <td>0x6E</td>
        <td>Request Id</td>
        <td>Incrémenté à chaque nouvel échange</td>
      </tr>
      <tr>
        <td>4</td>
        <td>0x10</td>
        <td>Numéro de message</td>
        <td>demande=0x01, réponse=0x81</td>
      </tr>
      <tr>
        <td>5</td>
        <td>0x01</td>
        <td>Type de message</td>
        <td>0x17=std</td>
      </tr>
      <tr>
        <td>6-7</td>
        <td>0x17 0x03</td>
        <td>Type de message</td>
        <td>0x03=?? (à 1h00 du matin)</td>
      </tr>
      <tr>
        <td>8-15</td>
        <td>0x29 0x00 0x15 0xA0 0x2F 0x00 0x04 0x08</td>
        <td>Inconnu</td>
        <td></td>
      </tr>
      <tr>
        <td>16-17</td>
        <td>0x00 0xD6</td>
        <td>Température intérieure x10</td>
        <td>0xD6=21,4°C</td>
      </tr>
      <tr>
        <td>18-19</td>
        <td>0x00 0xAF</td>
        <td>Température consigne x10</td>
        <td>0xAF=17,5°C</td>
      </tr>
      <tr>
        <td>20</td>
        <td>0x00</td>
        <td>Inconnu</td>
        <td>0x20=Mode auto</td>
      </tr>
      <tr>
        <td>21</td>
        <td>0x20</td>
        <td>Mode</td>
        <td>bit 4=Hors Gel</td>
      </tr>
    </tbody>
  </table>
