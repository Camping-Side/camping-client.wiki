저번 짤막한 회의 때 언급되었던 router 이동 시 next link와 mui material link 혼용 될 수 있는 문제와..

next의 prefetch 기능, 그리고 seo에 유리한 코드를 위해 (a 태그 내 href속성 필요!) next link를 custom 해보았습니다..

아직 main branch에 올리기 전이지만 참고 및 리뷰용? 으로 미리 올려둡니다.


먼저 custom component인 CustomLink.tsx 파일입니다.

```javascript
import React from "react";
import Link from "next/link";
import { ParsedUrlQueryInput } from "querystring";

type Href = {
    pathname: string;
    query: string | ParsedUrlQueryInput | null | undefined;
};

type Props = {
    href: Href | string;
    children: React.ReactNode;
};

export default function CustomLink(props: Props) {
    return (
        <Link
            href={{
                pathname:
                    typeof props.href === "string" ? props.href : props.href.pathname,
                query: typeof props.href !== "string" ? props.href.query : "",
            }}
            passHref
        >
            <a>{props.children}</a>
        </Link>
    );
}
```
props로 href와 children을 받습니다.
href는 object, string 2가지 type을 넘겨줄수 있어요! object는 querty string이 필요한경우, string은 단순 url입니다.
children은 link 내에 단순 text, 또는 react node를 넘겨주면됩니다. (ex. custom component)

사용예시입니다.

```javascript
import React from "react";
import Grid from "@mui/material/Grid";
import Typography from "@mui/material/Typography";
import CustomLink from "@cp/common/CustomLink";

export const Category = (props: any) => {
  return (
    <>
      {props.categoryList.map((category: any, index: number) => {
        return (
          <Grid item xs={2.4} key={index}>
            <CustomLink
              href={{
                pathname: "/shop/product",
                query: { category: category.name },
              }}
            >
              <img src={category.img} />
              <br />
              <Typography sx={{ fontWeight: "400", fontSize: "20px" }}>
                {category.name}
              </Typography>
            </CustomLink>
          </Grid>
        );
      })}
    </>
  );
};

```
querystring이 필요한경우 href안에 pathname, query로 이뤄진 object가 들어가면됩니다.
```javascript
<CustomLink></CustomLink>
```
로 감싸진 여러 node들은 children으로 넘겨지고, CustomLink.tsx에서 a태그로 감싸집니다.

![image](https://user-images.githubusercontent.com/59347641/214499464-8dcc9af9-88d0-44ca-9c78-89c504d3e708.png)

이렇게요! (href가 passHref속성으로 인해 넘겨진걸 볼 수 있습니다.)

children이 단순 text일 경우나 querystring이 필요없는 단순 이동일 경우 

```javascript
<CustomLink href={"/sample"}>샘플바로가기</CustomLink>
```
요렇게 넘겨주시면 됩니다!!!
