**# Teste# **
***
` if (sSistema == "teste") 
            {
                hTMLDocument = (mshtml.HTMLDocument)IExplorer.Document;
                foreach (IHTMLInputElement iHTMLInputElement in hTMLDocument.getElementsByTagName("input"))
                {
                    if (iHTMLInputElement.name == "login")
                        iHTMLInputElement.value = sLogin;
                }

                foreach (IHTMLInputElement iHTMLInputElement in hTMLDocument.getElementsByTagName("input"))
                {
                    if (iHTMLInputElement.name == "password")
                    {
                        iHTMLInputElement.value = sSenha;

                        mshtml.HTMLButtonElement hBotao;
                        hBotao = (mshtml.HTMLButtonElement)hTMLDocument.getElementById("loginForm:j_idt42");
                        hBotao.click();
                    }
                }
            }`

> 

### teste