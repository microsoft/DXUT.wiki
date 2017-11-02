See [DXUT for Win32 Desktop Update](http://blogs.msdn.com/b/chuckw/archive/2013/09/16/dxut-for-win32-desktop-update.aspx)

# Differences from the original DXUT11
* DXUT11 now makes use of the Standard C++ Library; no longer includes CGrowableArray or CDXUTStack

* All math functionality uses [DirectXMath](http://blogs.msdn.com/b/chuckw/archive/2012/03/27/introducing-directxmath.aspx) instead of legacy D3DXMath 

* Includes new helpers to replace common deprecated D3DX usage: DXUTCompileFromFile, DXUTCreateShaderResourceViewFromFile, DXUTCreateTextureFromFile, DXUTSaveTextureToFile

* This version only supports Direct3D 11. It has no support for Direct3D 9 or Windows XP. The following API elements are therefore no longer in DXUT11: 
 * DXUTDevice9.h/.cpp 
 * struct DXUTD3D9DeviceSettings 
 * enum DXUTDeviceVersion 
 * callbacks LPDXUTCALLBACKISD3D9DEVICEACCEPTABLE, LPDXUTCALLBACKD3D9DEVICECREATED, LPDXUTCALLBACKD3D9DEVICERESET, LPDXUTCALLBACKD3D9FRAMERENDER, LPDXUTCALLBACKD3D9DEVICELOST, LPDXUTCALLBACKD3D9DEVICEDESTROYED 
 * DXUTSetCallbackD3D9DeviceAcceptable, DXUTSetCallbackD3D9DeviceCreated, DXUTSetCallbackD3D9DeviceReset, DXUTSetCallbackD3D9FrameRender, DXUTSetCallbackD3D9DeviceLost, DXUTSetCallbackD3D9DeviceDestroyed 
 * DXUTSetD3DVersionSupport. DXUTGetD3D9Object, DXUTGetD3D9Device, DXUTGetD3D9PresentParameters, DXUTGetD3D9BackBufferSurfaceDesc, DXUTGetD3D9DeviceCaps, DXUTGetD3D9DeviceCaps, DXUTDoesAppSupportD3D9, DXUTIsAppRenderingWithD3D9 
DXUTIsD3D11Available, DXUTDoesAppSupportD3D11, DXUTIsAppRenderingWithD3D11 
 * DXUTSnapD3D9Screenshot, DXUTD3DFormatToString, DXUTConvertDeviceSettings11to9, DXUTConvertDeviceSettings9to11, ConvertFormatD3D9ToDXGI, ConvertFormatDXGIToD3D9, DXUTTraceDecl, DXUTTraceD3DDECLUSAGEtoString, DXUTTraceD3DDECLMETHODtoString, DXUTTraceD3DDECLTYPEtoString 
 * DXUTCreateRefDevice9 
 * CDXUTXFileMesh

* DXUT11 no longer uses the legacy DXERR.LIB or DXERR9.LIB. It includes a copy of the [standalone DxErr](http://blogs.msdn.com/b/chuckw/archive/2012/04/24/where-s-dxerr-lib.aspx).

* Removed legacy functionality: DXUTReLaunchMediaCenter, SDKWaveFile.h/.cpp, SDKSound.h/.cpp

* The `#define DXUT_VERSION` indicates the release version as a decimal number.

# Building
This code is designed to build with Visual Studio 2013 or later. It requires Direct3D 11 headers from the Windows 8.x SDK. Visual Studio 2013 or later includes the Windows 8.1 SDK.

This library has been updated to work without requiring any content from the DirectX SDK. For details, see [Where is the DirectX SDK?](http://msdn.microsoft.com/en-us/library/ee663275.aspx ) and [Where is the DirectX SDK (2013 Edition)?](http://blogs.msdn.com/b/chuckw/archive/2013/07/01/where-is-the-directx-sdk-2013-edition.aspx).

# Adding to a VS solution
You can either use the [Add References feature](http://blogs.msdn.com/b/vcblog/archive/2010/05/03/flexible-project-to-project-references.aspx) to reference the DXUT ``vcxproj`` files in your solution, or more commonly you just add the various DXUT files directly to your project. By convention, they are put into a "DXUT" filter and this includes both Core and Optional content--only Core is 'required'.

<table>
 <tr>
  <td>DXUT_2017_Win10</td>
  <td>Windows desktop applications for Windows Vista SP2 or later building with VS 2017 Community, Professional or higher with the Windows 10 SDK (16299).</td>
 </tr>
 <tr>
  <td>DXUT_DirectXTK_2017_Win10</td>
  <td>Same as above but without the DDSTextureLoader, ScreenGrab or WICTextureLoader modules as it's assumed you'll be linking with <a href="https://github.com/Microsoft/DirectXTK">DirectXTK</a> which already has them.</td>
 </tr>
</table>

> For VS 2017, use of the [15.3 update](https://blogs.msdn.microsoft.com/chuckw/2017/08/14/visual-studio-2017-15-3-update/) or later is recommended.

<table>
 <tr>
  <td>DXUT_2015<br />DXUT_DirectXTK_2015</td>
  <td>Windows desktop applications for Windows Vista SP2 or later building with VS 2015 Express for Desktop, VS 2015 Community, VS 2015 Professional or higher.</td>
 </tr>
 <tr>
  <td>DXUT_2015_Win10<br />DXUT_DirectXTK_2015_Win10</td>
  <td>Windows desktop applications for Windows Vista SP2 or later building with VS 2015 Express for Desktop, VS 2015 Community, VS 2015 Professional or higher with the Windows 10 SDK (14393).</td>
 </tr>
</table>

> For VS 2015, use of the [Update 3](https://blogs.msdn.microsoft.com/chuckw/2016/06/27/visual-studio-2015-update-3/) is recommended.

<table>
 <tr>
  <td>DXUT_2013<br />DXUT_DirectXTK_2013</td>
  <td>Windows desktop applications for Windows Vista SP2 or later building with VS 2013 Express for Desktop, VS 2013 Community, VS 2013 Professional or higher.</td>
 </tr>
 <tr>
  <td>DXUT_2013_Win10</td>
  <td>Windows desktop applications building with VS 2013 Express for Desktop, VS 2013 Community, VS 2013 Professional or higher with the Windows 10 SDK (14393).</td>
 </tr>
</table>

> For VS 2013, use of the [Update 5](https://blogs.msdn.microsoft.com/chuckw/2015/07/20/visual-studio-2013-update-5/) is recommended.

In your application's project settings, on the "C++ / General" page set Configuration to "All Configurations", set Platform to "All Plaforms", and then add the path `$(SolutionDir)\DXUT\Core;$(SolutionDir)\DXUT\Optional;` to the _Additional Include Directories_ properties. Click Apply.

# Direct3D 11.1
If Direct3D 11.1 is supported on the platform at runtime, DXUT will have a Direct3D 11.1 device and immediate device context available for use. If the system only supports DirectX 11.0, these two interface pointers will be null.

    auto dev1 = DXUTGetD3D11Device1();
    auto context1 = DXUTGetD3D11DeviceContext1();
    
    if ( dev1 )
        // platform supports DirectX 11.1 or later

DirectX 11.1 is supported on Windows 8.0 or later, and Windows 7 Service Pack 1 with [KB2670838](http://support.microsoft.com/kb/2670838) installed. Note that DirectX 11.1 specific hardware features including Feature Level 11.1 are only available on Windows 8.x.

* [Direct3D 11.1 Features](http://msdn.microsoft.com/en-us/library/hh404562.aspx)
* [Platform Update for Windows 7](http://msdn.microsoft.com/en-us/library/jj863687.aspx)
* [DirectX 11.1 and Windows 7 Update](http://blogs.msdn.com/b/chuckw/archive/2013/02/26/directx-11-1-and-windows-7-update.aspx)
* [DirectX 11.1 and Windows 7](http://blogs.msdn.com/b/chuckw/archive/2012/11/14/directx-11-1-and-windows-7.aspx)

# Direct3D 11.2
_DXUT support for Direct3D 11.2 is optional since it requires the Windows 8.1 SDK. To enable this support, add a PreprocessorDefine to your VS 2013 project ``USE_DIRECT3D11_2``._

If Direct3D 11.2 is supported on the platform at runtime, DXUT will have a Direct3D 11.2 device and immediate device context available for use. If the system only supports DirectX 11.0 or 11.1, these two interface pointers will be null.

    auto dev2 = DXUTGetD3D11Device2();
    auto context2 = DXUTGetD3D11DeviceContext2();

    if ( dev2 )
        // platform supports DirectX 11.2 or later

DirectX 11.2 is supported on Windows 8.1 or later. The primary feature it provides is Tiled Resources.

* [Direct3D 11.2 Features](http://msdn.microsoft.com/en-us/library/windows/desktop/dn312084.aspx)

# Direct3D 11.3
_DXUT support for Direct3D 11.3 is optional since it requires the Windows 10 SDK. To enable this support, add a PreprocessorDefine to your VS 2015 project ``USE_DIRECT3D11_3``._

If Direct3D 11.3 is supported on the platform at runtime, DXUT will have a Direct3D 11.3 device and immediate device context available for use. If the system only supports DirectX 11.0, 11.1 or 11.2, these two interface pointers will be null.

    auto dev3 = DXUTGetD3D11Device3();
    auto context3 = DXUTGetD3D11DeviceContext3();

    if ( dev3 )
        // platform supports DirectX 11.3 or later

DirectX 11.3 is supported on Windows 10.

* [Direct3D 11.3 Features](https://msdn.microsoft.com/en-us/library/windows/desktop/dn914596.aspx)

# Direct3D 11.4
_DXUT support for Direct3D 11.4 is optional since it requires the Windows 10 SDK (14393 or later). To enable this support, add a PreprocessorDefine to your VS 2015/VS 2017 project ``USE_DIRECT3D11_4``._

If Direct3D 11.4 is supported on the platform at runtime, DXUT will have a Direct3D 11.4 device and immediate device context available for use. If the system only supports DirectX 11.0, 11.1 11.2, or 11.3, these two interface pointers will be null.

    auto dev4 = DXUTGetD3D11Device4();
    auto context4 = DXUTGetD3D11DeviceContext4();

    if ( dev4 )
        // platform supports DirectX 11.4 or later

DirectX 11.4 is supported on Windows 10 (15086) or later.

> ``D3D11_FEATURE_D311_OPTIONS4`` was added to Windows 10 (14393)

* [Direct3D 11.4 Features](https://msdn.microsoft.com/en-us/library/windows/desktop/mt661819.aspx)

# Using in combination with DirectXTK
This updated version of DXUT11 includes copies of the standalone modules DDSTextureLoader, WICTextureLoader, and ScreenGrab to provide support previously provided by the deprecated D3DX11 library. These modules are also present in the [DirectX Tool Kit](http://go.microsoft.com/fwlink/?LinkId=248929) library. If you are using both DXUT and DirectXTK in the same project, you need to remove these three modules (`DDSTextureLoader.h`, `DDSTextureLoader.cpp`, `ScreenGrab.h`, `ScreenGrab.cpp`, `WICTextureLoader.h`, and `WICTextureLoader.cpp`) from `DXUT\Core` to avoid link errors or header-mismatch.

Removing the `DXUT\Optional\SDKmesh.*` files is also recommended. Use the DirectXTK Model class instead.

You need to add the `DirectXTK\Inc` folder to the Additional Includes search path for DXUT.

See [this sample](http://code.msdn.microsoft.com/DXUTDirectXTK-Simple-Win32-9cf797e9).

Note that DXUT uses left-handed view coordinates. Many aspects of DirectXTK default to right-handed view coordinates, but can be made to work with left-handed as well.

# Dependencies 
The DXUT library requires the [D3DCompile DLL](http://blogs.msdn.com/b/chuckw/archive/2012/05/07/hlsl-fxc-and-d3dcompile.aspx) to be present at runtime.

* When using the Windows 8.1 SDK . Windows 10 SDK and targeting only Windows 8.1 or Windows 10, you can rely on the `D3DCompile_47.DLL` to be present on the system as part of the OS image.

* When using the Windows 8.x SDK or Windows 10 SDK and targeting Windows Vista or later, you can include the `D3DCompile_46.DLL` or `D3DCompile_47.DLL` side-by-side with your application copying the file from the REDIST folder.

    ``%ProgramFiles(x86)%\Windows kits\8.0\Redist\D3D\arm, x86 or x64``
    
    ``%ProgramFiles(x86)%\Windows kits\8.1\Redist\D3D\arm, x86 or x64``

    ``%ProgramFiles(x86)%\Windows kits\10\Redist\D3D\arm, x86 or x64``

DXUT makes use of `LOAD_LIBRARY_SEARCH_SYSTEM32` which requires [KB 2533623](http://support.microsoft.com/kb/2533623) to be installed (already included with Windows Vista Service Pack 2 and Windows 7 Service Pack 1).
 
When creating a device with the `D3D11_CREATE_DEVICE_DEBUG` flag, you must have the [correct version](http://blogs.msdn.com/b/chuckw/archive/2012/11/30/direct3d-sdk-debug-layer-tricks.aspx) of the SDKDebugLayer installed on your system for your OS.

# Release Notes
DXUT currently requires that ``Font.DDS`` be available in the ``Media\UI`` folder. ``DXUTControls.DDS`` is not actually read at runtime, but is included for completeness.

