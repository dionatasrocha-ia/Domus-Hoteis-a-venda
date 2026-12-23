#!/usr/bin/env python3
"""Robô que envia por e-mail, todo dia, o link do relatório "Hotéis à venda PA e MG".

Usa só a biblioteca padrão do Python 3.8+ e o SMTP do Gmail.
A senha NÃO fica no código: vem da variável de ambiente GMAIL_SENHA_APP
(senha de app do Google, 16 letras — não é a senha normal da conta).

Uso:
    python enviar_link.py            envia o e-mail
    python enviar_link.py --teste    só mostra o e-mail na tela, sem enviar
"""
import os
import smtplib
import ssl
import sys
from datetime import datetime
from email.message import EmailMessage

# ---------------- configuração ----------------
LINK_RELATORIO = "https://claude.ai/artifact/UCm78do9iYuNZSwqKf1Nfz"
REMETENTE = os.environ.get("GMAIL_USUARIO") or "dionatas.rocha@gmail.com"
# vários destinatários: separe por vírgula em EMAIL_DESTINO
DESTINATARIOS = [e.strip() for e in (os.environ.get("EMAIL_DESTINO") or "dionatas.rocha@gmail.com").split(",") if e.strip()]
SENHA_APP = os.environ.get("GMAIL_SENHA_APP", "").replace(" ", "")
# ----------------------------------------------


def montar_email() -> EmailMessage:
    hoje = datetime.now().strftime("%d/%m/%Y")
    msg = EmailMessage()
    msg["Subject"] = f"Hotéis à venda PA e MG - relatório de {hoje}"
    msg["From"] = REMETENTE
    msg["To"] = ", ".join(DESTINATARIOS)
    texto = (
        f"Bom dia,\n\n"
        f"O relatório de hotéis, pousadas e motéis à venda foi atualizado hoje ({hoje}).\n\n"
        f"Abrir o relatório: {LINK_RELATORIO}\n\n"
        f"Os anúncios novos aparecem com estrela no início da tabela. "
        f"Use os filtros de cada coluna para ver por cidade, valor, quartos e área.\n"
    )
    msg.set_content(texto)
    msg.add_alternative(
        f"""<div style="font-family:Arial,sans-serif;font-size:15px;color:#14252b">
<p>Bom dia,</p>
<p>O relatório de hotéis, pousadas e motéis à venda foi atualizado hoje ({hoje}).</p>
<p><a href="{LINK_RELATORIO}" style="background:#0d5c63;color:#ffffff;padding:10px 18px;border-radius:5px;text-decoration:none;font-weight:bold">Abrir o relatório</a></p>
<p>Os anúncios novos aparecem com estrela (&#9733;) no início da tabela. Use os filtros de cada coluna para ver por cidade, valor, quartos e área.</p>
<p style="color:#5b6b72;font-size:13px">Se o botão não abrir, copie este endereço: {LINK_RELATORIO}</p>
</div>""",
        subtype="html",
    )
    return msg


def main() -> int:
    msg = montar_email()
    if "--teste" in sys.argv:
        print(f"De: {msg['From']}\nPara: {msg['To']}\nAssunto: {msg['Subject']}\n")
        print(msg.get_body(preferencelist=("plain",)).get_content())
        return 0
    if not SENHA_APP:
        print("ERRO: defina a variável de ambiente GMAIL_SENHA_APP com a senha de app do Google.")
        return 1
    try:
        with smtplib.SMTP_SSL("smtp.gmail.com", 465, context=ssl.create_default_context(), timeout=60) as smtp:
            smtp.login(REMETENTE, SENHA_APP)
            smtp.send_message(msg)
    except smtplib.SMTPAuthenticationError:
        print("ERRO: o Gmail recusou o login. Confira o e-mail e a senha de app (não é a senha normal).")
        return 2
    except Exception as e:  # rede, DNS, timeout
        print(f"ERRO ao enviar: {e}")
        return 3
    print(f"E-mail enviado para {msg['To']} em {datetime.now():%d/%m/%Y %H:%M}.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
