## Eclipse / OSGI 
* License: EPL
* **Not** compatible with GPL, but we only link against this stuff (=> Needs exception clause)

## AntLR  
* Website: http://www.antlr.org/
* License: New BSD License (http://www.antlr.org/license.html)
* Compatible to LGPLv3 (http://www.gnu.org/licenses/license-list.html#GPLCompatibleLicenses)

## log4j 
* Website: http://logging.apache.org/log4j/
* License: Apache 2.0 (included in jar-file)
* Compatible to LGPLv3 (http://www.gnu.org/licenses/license-list.html#GPLCompatibleLicenses)

## JavaCup  
* Website: http://www.cs.princeton.edu/~appel/modern/java/CUP/
* License: some-license-whose-name-matthias-does-not-know (http://www.cs.princeton.edu/~appel/modern/java/CUP/#LICENSE)
JavaCup Website says
   This is an open source license. It is also GPL-Compatible (see entry for "Standard ML of New Jersey"). The portions of CUP output which are hard-coded into the CUP source code are (naturally) covered by this same license, as is the CUP runtime code linked with the generated parser. 
Open Question: Under which license will Jochen distribute JavaCupJoHo.

## Jung 
* Website: http://jung.sourceforge.net/faq.html
* License: BSD (http://jung.sourceforge.net/faq.html#license)
* License online: http://jung.sourceforge.net/license.txt (BSD 3-clause)
* Open Questions: BSD with or without advertising clause

Comments Matthias: 
Compatible to LGPLv3 if license is 3-clause-license (http://www.gnu.org/licenses/license-list.html#GPLCompatibleLicenses)
Do we have to ship the BSD license with Jung plugin? I can not find the license in the repository!

## Batik 
* Website: http://xmlgraphics.apache.org/batik/
* License: Apache 2.0 (included in all jar-files)

## Apache Commons Collections 
* Website: http://commons.apache.org/collections/
* License: Apache 2.0 (license in jar-files)

## Colt 
* Website: http://acs.lbl.gov/software/colt/
* License Texts:

Packages cern.colt* , cern.jet*, cern.clhep

    Copyright (c) 1999 CERN - European Organization for Nuclear Research.

    Permission to use, copy, modify, distribute and sell this software and its documentation for any purpose is hereby granted without fee, provided that the above copyright notice appear in all copies and that both that copyright notice and this permission notice appear in supporting documentation. CERN makes no representations about the suitability of this software for any purpose. It is provided "as is" without expressed or implied warranty.

Packages hep.aida.*

    Written by Pavel Binko, Dino Ferrero Merlino, Wolfgang Hoschek, Tony Johnson, Andreas Pfeiffer, and others. Check the FreeHEP home page for more info. Permission to use and/or redistribute this work is granted under the terms of the LGPL License, with the exception that any usage related to military applications is expressly forbidden. The software and documentation made available under the terms of this license are provided with no warranty.

## Xerces 
* License: Apache v2 (not in jar-file)

## Xalan 
* License: Apache v2 (not in jar-file)

## Concurrent 
* License Text:
All classes are released to the public domain and may be used for any purpose whatsoever without permission or acknowledgment. 
Portions of the CopyOnWriteArrayList and ConcurrentReaderHashMap classes are adapted from Sun JDK source code. 
These are copyright of Sun Microsystems, Inc, and are used with their kind permission.

## Mozilla Rhino (only js.jar) 
* Website: http://www.mozilla.org/rhino/
* License: MPL/GPL 2.0

## Petruchio 
* Website: http://petruchio.informatik.uni-oldenburg.de/
* License: unknown

License Text:
   Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:
   Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
   Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.


## PEA 
* Website: http://csd.informatik.uni-oldenburg.de/projects/pea.html
* License: GPL

## CZT (Community Z Tools) 
* Website: http://czt.sourceforge.net/
* License: BSD License

## srParse 
* Library zum parsen von Requirements von Amalinda
* License: unknown/Bosch proprietary?

## Prefuse  
* Website: http://prefuse.org/
* License: New BSD License (http://prefuse.org/license-prefuse.txt)
* Compatible to LGPLv3 (http://www.gnu.org/licenses/license-list.html#GPLCompatibleLicenses)

Comments Matthias:
Do we have to ship the BSD license with prefuse plugin? I can not find the license in the repository!


## VCC Prelude 
* Website: http://research.microsoft.com/en-us/projects/vcc/
* License: Unknown

Comments Matthias:
We should avoid to ship the VccPrelude.


## Z3 
As far as I (Matthias) know, Z3 is not in the repository any more and we are not planning to add Z3. 


## ThirdPartySoftware used in WebInterface
Ace: http://ace.ajax.org (seems to have some proprietary licence)
JSTL: https://jstl.java.net (CDDL and GPLv2)
JSON: http://www.json.org/ (GPL incompatible)

Note from Matthias: I think we will never ship the website together with ULTIMATE

## Note
New BSD License ## Modified BSD License ## 3-clause BSD License  BSD License without advertising clause.