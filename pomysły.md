# Konfiguracja provider
zapisywać konfigurację (o ile to możliwe działającą) do META-INF/sorcer/provider.config
META-INF/sorcer/provider.policy w service.jar providera.

Sorcer będzie kopiował config do katalogu z konfiguracjami i użytkownik będzie mógł go edytować, uzywając oryginalnej wersji w jar jako defaults

# platforma
<table>
 <tr><td><table><caption>services</caption>
  <tr>
   <td>river (reggie, mahalo)</td>
   <td>blitz</td>
   <td>sorcer (jobber, tasker)</td>
  </tr>
 </table></td></tr>
 <tr><td><table><caption>platform</caption>
  <tr>
   <td>sigar</td>
   <td>berkeley-db</td>
   <td>cglib</td>
   <td>rio-api</td>
   <td>net.jini:jsk-lib</td>
   <td>sorcer-api, provider-common</td>
  </tr>
 </table></td></tr>
 <tr><td><table><caption>base</caption>
  <tr><td>rio-start</td></tr>
  <tr><td>river</td></tr>
  <tr><td>sorcer-start (boot)</td></tr>
 </table></td></tr>
</table>