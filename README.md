import os, random
random.seed(4)

def snow(n,h,r,dur,op):
    s=''
    for _ in range(n):
        x,y,d=random.randint(0,1200),random.randint(0,h),dur*random.uniform(.8,1.2)
        c=f'<circle cx="{x}" cy="{y}" r="{r*random.uniform(.6,1.3):.1f}"/>'
        s+=f'<g opacity="{op}"><g class="f" style="animation-duration:{d:.1f}s;animation-delay:-{random.uniform(0,d):.1f}s">{c}</g></g>'
    return f'<g fill="#fff">{s}</g>'

def tree(x,y,s):
    return f'<g transform="translate({x} {y}) scale({s})"><path d="M0 -90L-34 -20H0Z M0 -60L-42 15H0Z" fill="#2b6f86"/><path d="M0 -90L34 -20H0Z M0 -60L42 15H0Z" fill="#17475f"/><path d="M0 -90L-13 -62L0 -68L13 -62Z" fill="#eaf8ff"/></g>'

def cube(x,y,s,d):
    return f'<g transform="translate({x} {y}) scale({s})"><g class="b" style="animation-delay:-{d}s"><path d="M0 -50L50 -25L0 0L-50 -25Z" fill="#e6f9ff"/><path d="M-50 -25L0 0V56L-50 31Z" fill="#6cc7ee"/><path d="M50 -25L0 0V56L50 31Z" fill="#2f7fc4"/><path d="M-50 -25L0 0L50 -25M0 0V56" fill="none" stroke="#fff" opacity=".8"/></g></g>'

def svg(h,title,body):
    return f'''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 {h}" role="img" aria-label="{title}" font-family="'Segoe UI',Ubuntu,sans-serif">
<style>.f{{animation:f linear infinite}}@keyframes f{{from{{transform:translate(0,-{h}px)}}50%{{transform:translate(18px,0)}}to{{transform:translate(0,{h}px)}}}}
.b{{animation:b 5s ease-in-out infinite}}@keyframes b{{50%{{transform:translateY(-14px)}}}}
.a{{animation:a 9s ease-in-out infinite alternate}}@keyframes a{{to{{transform:translateX(70px);opacity:.25}}}}
@media (prefers-reduced-motion:reduce){{*{{animation:none!important}}}}</style>
<defs><linearGradient id="sky" x2="0" y2="1"><stop stop-color="#07152e"/><stop offset="1" stop-color="#1b4a75"/></linearGradient>
<filter id="blur" x="-50%" y="-200%" width="200%" height="500%"><feGaussianBlur stdDeviation="18"/></filter><clipPath id="c"><rect width="1200" height="{h}" rx="20"/></clipPath></defs>
<g clip-path="url(#c)"><rect width="1200" height="{h}" fill="url(#sky)"/>{body}</g></svg>'''

hero = (
 '<g filter="url(#blur)" fill="none" stroke-width="26" opacity=".55"><path class="a" d="M380 90Q620 0 800 80T1180 50" stroke="#4ef0c0"/><path class="a" style="animation-delay:-4s" d="M520 140Q760 60 940 120T1200 110" stroke="#8b7cf6"/></g>'
 + snow(45,420,1.4,16,.6)
 + '<path d="M0 330L190 205L330 300L520 215L700 320L900 190L1200 320V420H0Z" fill="#245a84"/><path d="M190 205L150 232L190 225L225 229ZM900 190L850 222L898 213L950 212ZM520 215L485 234L520 231L558 235Z" fill="#dff3ff"/>'
 + '<path d="M0 350Q250 300 560 355T1200 330V420H0Z" fill="#a9d4ee"/>'
 + tree(680,345,.8)+tree(735,362,1.1)+tree(1125,355,1.25)+tree(1070,340,.7)
 + '<ellipse cx="920" cy="352" rx="125" ry="20" fill="#0b2a4a" opacity=".25"/>'
 + cube(920,262,1.25,0)+cube(835,170,.55,1.6)+cube(1020,135,.7,3.1)
 + '<path d="M0 385Q300 345 650 395T1200 375V420H0Z" fill="#f2fbff"/>'
 + '<g fill="#fff"><text x="70" y="145" font-size="76" font-weight="800">Soumojit Sarkar</text><text x="72" y="198" font-size="24" fill="#8fe3ff">Data Science, Machine Learning and Agentic AI</text><text x="72" y="248" font-size="21">I turn messy data into decisions,</text><text x="72" y="277" font-size="21">and models into products people use.</text></g>'
 + snow(40,420,3,9,.85))

footer = (snow(35,170,2,8,.8)
 + '<path d="M0 135Q300 95 600 135T1200 120V170H0Z" fill="#f2fbff"/>'
 + tree(110,135,.75)+tree(165,142,.5)+tree(1040,138,.55)+tree(1100,130,.8)
 + '<text x="600" y="75" text-anchor="middle" font-size="30" font-weight="700" fill="#fff">Data, decisions, delivery</text>')

os.makedirs('assets', exist_ok=True)
open('assets/hero-winter.svg','w',encoding='utf-8').write(svg(420,'Soumojit Sarkar: Data Science, Machine Learning and Agentic AI',hero))
open('assets/footer-winter.svg','w',encoding='utf-8').write(svg(170,'Data, decisions, delivery',footer))
