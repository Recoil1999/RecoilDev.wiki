# 
In recoil, texture repeats are found across all levels. Not just that, the repeating texture's sizes vary from mission to mission, even in the same `*texture*.zbd` across various `m*` folders.
Manual touchups will be required even with AI processed textures, to minimise the amount of redundant work needed.

# [All texture.xlsx](https://github.com/Recoil1999/RecoilDev/files/8859462/All.texture.xlsx)
* Remaining work in the catalogue `All texture.xlsx`; Unique and RepeatsOrganized similar to `rtexture4_Catalouge.xlsx`
* [PixelFormat Enum](https://docs.microsoft.com/en-us/dotnet/api/system.drawing.imaging.pixelformat?view=dotnet-plat-ext-6.0) 
<html>
<body>
<!--StartFragment-->

 Format24bppRgb | 137224 | Specifies that the format is 24 bits per pixel; 8 bits each are used for the red, green, and blue components.
-- | -- | --
 Format32bppArgb | 2498570 | Specifies that the format is 32 bits per pixel; 8 bits each are used for the alpha, red, green, and blue components.

<!--EndFragment-->
</body>
</html>


# [rtexture4_Catalouge.xlsx](https://github.com/Recoil1999/RecoilDev/files/8830126/rtexture4_Catalouge.xlsx)

^ the above file is divided into the following workbooks 
* rtexture4 (source data)
* Unique
* RepeatsOrganized (Scroll to the left to see repeats of each file)
* CrossCheck
* RepeatsRaw




#### Get texture info to excel

A simple Powershell script will give you that info quickly, and then you can copy/paste it into Excel and format it as needed.

```
Function Get-Image{
Param(
     [Parameter(ValueFromPipeline=$true)]
     [System.IO.FileINfo]$file
)
begin{        
     [System.Reflection.Assembly]::LoadWithPartialName("System.Drawing") |Out-Null 
}
process{
      if( $file.Exists){
           $img=[System.Drawing.Image]::FromFile($file)
           $image=$img.Clone()
           $img.Dispose()
           $image | Add-Member `
                          -MemberType NoteProperty `
                          -Name Filename `
                          -Value $file.FUllname `
                          -PassThru
      }else{
           Write-Host "File not found: $file" -fore yellow       
      }   
 }    
end{}
}
dir C:\test\*.png | Get-Image
dir C:\test\*.png -Recurse | Get-Image  | select filename, Width, Height,     PixelFormat | ft -auto
```
`C:\test\*.png`
In the last two lines, replace ^ with the top level folder containing your .png files.