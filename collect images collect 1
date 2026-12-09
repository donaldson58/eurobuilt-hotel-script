Add-Type -AssemblyName System.Windows.Forms
$d="$env:USERPROFILE\Desktop\eurobuild-hotel";$f="$d\index.html";$img="$d\images";New-Item -ItemType Directory -Force $img|Out-Null
$ru=-join([char]0x043C,[char]0x0430,[char]0x0441,[char]0x043B,[char]0x0435,[char]0x043D,[char]0x043D,[char]0x0438,[char]0x0446,[char]0x0430)
$map=[ordered]@{
"mandazi-and-chai"=@("*East*African*Chai*","1 of 6: MANDAZI AND CHAI (chai and mandazi on a tray)")
"mahamri-and-beans"=@("*Mahamri*mbaazi*","2 of 6: MAHAMRI AND BEANS (mahamri with pigeon peas)")
"virgin-mojito"=@("*Virgin*Mojito*","3 of 6: VIRGIN MOJITO (green mint drink)")
"full-hotel-breakfast"=@("*822399581996094100*","4 of 6: FULL HOTEL BREAKFAST (eggs, sausages, beans, toast)")
"pancakes-and-honey"=@("*$ru*","5 of 6: PANCAKES AND HONEY (pancake stack with honey)")
"tropical-fruit-platter"=@("*1116470563913352702*","6 of 6: TROPICAL FRUIT PLATTER (mixed fruit platter)")}
$roots="$env:USERPROFILE\Downloads","$env:USERPROFILE\Desktop","$env:USERPROFILE\Pictures","$env:USERPROFILE\Documents"
$files=Get-ChildItem $roots -Recurse -Depth 2 -File -ErrorAction SilentlyContinue|Where-Object{$_.Extension -match '^\.(jpe?g|png|webp|jfif)$' -and $_.FullName -notlike "$img*"}|Sort-Object LastWriteTime -Descending
$top=New-Object System.Windows.Forms.Form -Property @{TopMost=$true}
foreach($k in $map.Keys){
 $s=$files|Where-Object{$_.Name -like $map[$k][0]}|Select-Object -First 1
 if($s){Copy-Item $s.FullName "$img\$k.jpg" -Force;"OK        $k"}
 else{$dlg=New-Object System.Windows.Forms.OpenFileDialog
  $dlg.Title="Choose photo "+$map[$k][1];$dlg.Filter="Images|*.jpg;*.jpeg;*.png;*.webp;*.jfif";$dlg.InitialDirectory="$env:USERPROFILE\Downloads"
  if($dlg.ShowDialog($top) -eq "OK"){Copy-Item $dlg.FileName "$img\$k.jpg" -Force;"OK (picked) $k"}else{"SKIPPED   $k"}}}
$u="file:///"+$f.Replace('\','/')+"#menu"
try{Start-Process chrome $u}catch{Start-Process $f}
