* How to find codes (Repository structure).
* Best Practices in Coding.
* How to configure WSO2 code style template.
* Useful  IntelliJ IDEA plugins.
* How to publish your connector in WSO2 connector store.


# Best Practices in Coding.

Code readability is a universal subject in the world of computer programming. This article will detail the most important best practices when writing readable code.

## Why it is important 

80% of the lifetime cost of a piece of software goes to maintenance.
Hardly any software is maintained for its whole life by the original author
Good quality code improves the readability of the software, allowing engineers to understand new code more quickly and thoroughly.
If you ship your source code as a product, you need to make sure it is as well packaged
and clean as any other product you create.

## Beginning Comments

All source files should begin with a c-style comment that lists the programmer(s), the date, a
copyright notice, and also a brief description of the purpose of the program. For example:

Ex 1.
`/*
 * Classname
*
 * Version info
 *
 * Copyright notice
 */
`
Ex 2.

`/*
 * Copyright (c) 2018, WSO2 Inc. (http://www.wso2.org) All Rights Reserved.
 *
 * WSO2 Inc. licenses this file to you under the Apache License,
 * Version 2.0 (the "License"); you may not use this file except
 * in compliance with the License.
 * You may obtain a copy of the License at
 *
 * http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */
`
