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
This code is designed to build with Visual Studio 2010 or later. It requires Direct3D 11 headers from the Windows 8.x SDK. Visual Studio 2012 or later includes the Windows 8.x SDK. Visual Studio 2010 users must install the [standalone Windows 8.1 SDK](http://go.microsoft.com/fwlink/?LinkID=323507). Details on using the Windows 8.x SDK with VS 2010 are described on the [Visual C++ Team Blog](http://blogs.msdn.com/b/vcblog/archive/2012/11/23/using-the-windows-8-sdk-with-visual-studio-2010-configuring-multiple-projects.aspx).

This library has been updated to work without requiring any content from the DirectX SDK. For details, see [Where is the DirectX SDK?](http://msdn.microsoft.com/en-us/library/ee663275.aspx ) and [Where is the DirectX SDK (2013 Edition)?](http://blogs.msdn.com/b/chuckw/archive/2013/07/01/where-is-the-directx-sdk-2013-edition.aspx).


