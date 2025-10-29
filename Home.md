http://go.microsoft.com/fwlink/?LinkId=320437

:warning: *This project is 'archived'. It is still available for use for legacy projects or when using older developer education materials, but use of it for new projects is not recommended.*

[![GitHub Release Date](https://img.shields.io/github/release-date/Microsoft/DXUT?style=for-the-badge)](https://github.com/microsoft/DXUT/releases/latest) ![GitHub last commit](https://img.shields.io/github/last-commit/Microsoft/DXUT?style=for-the-badge)

![Azure DevOps Win32](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2209?label=BUILD%20%28Win32%29&style=for-the-badge) ![Azure DevOps VS 2022](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2210?label=BUILD%20%28VS%202022%29&style=for-the-badge)

![Azure DevOps CMake](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2211?label=BUILD%20%28CMake%29&style=for-the-badge) ![Azure DevOps CMake VS 2022](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2212?label=BUILD%20%28CMake%20VS%202022%29&style=for-the-badge) ![Azure DevOps MinGW](https://img.shields.io/azure-devops/build/mscodehub/514a36ae-ffa9-45c7-ad7b-e40d8c3f6ccf/2213?label=BUILD%20%28MinGW%29&style=for-the-badge)

![DirectX Logo](https://github.com/Microsoft/DXUT/wiki/Dx_logo.GIF) **DXUT for Direct3D 11** is a "GLUT"-like framework for Direct3D 11.x Windows desktop applications; primarily samples, demos, and prototypes.

See this [blog post](https://walbourn.github.io/dxut-for-win32-desktop-update/) for an overview

[[DXUT]] framework

[[Samples]]

[[Resources]]

# Disclaimer

DXUT is being provided as a porting aid for older code that makes use of the legacy DirectX SDK, the deprecated D3DX9/D3DX11 library, and the DXUT11 framework. It is a cleaned up version of the original DXUT11 that will build with the Windows 8.x SDK and does not make use of any legacy DirectX SDK or DirectSetup deployed components.

* The DXUT framework is for use in *Win32 desktop applications*. It not usable for Windows Store apps on Windows 8.x or Windows RT. It does not support Windows phone or Xbox One. It does not support the Universal Windows Platform.
* This version of DXUT only supports *Direct3D 11*, and therefore is not compatible with Windows XP or early versions of Windows Vista.

For the most part the DXUT device enumeration and windows message handling is overly complex and has a bit too much of the 'everything and the kitchen sink' going on. It includes a lot of stuff for older versions of the OS which are not really relevant, and it has some really strange quirks and buggy behaviors in places as it's been ported multiple times dating back to DirectX 8. New projects should strongly consider avoiding it.

For utility support like loading textures, rendering models, etc, consider the [DirectX Tool Kit for DX11](https://walbourn.github.io/directxtk/). For the basic swapchain and render loop, look at the [Direct3D Game VS Template](https://walbourn.github.io/direct3d-win32-game-visual-studio-template/). For modern device enumeration and various swapchain optional features, see [DeviceResources](https://walbourn.github.io/direct3d-game-visual-studio-templates-redux//).

# vcpkg C++ Package Manager

DXUT has a vcpkg installation [port](https://github.com/microsoft/vcpkg/tree/master/ports/dxut) as well.

# Porting from D3DX
See [this post](https://aka.ms/Kfsdiu) for a complete listing of D3DX equivalents.

# Support

For questions, consider using [Stack Overflow](https://stackoverflow.com/questions/tagged/dxut) with the *dxut* tag.

# Contributing

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

# Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos are subject to those third-party's policies.

# Credits

The DXUT library is the work of Shanon Drone, Jason Sandlin, and David Tuft with contributions from David Cook, Kev Gee, Matt Lee, and Chuck Walbourn.
