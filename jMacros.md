Estou aqui para disponibilizar a vocês, pack de macros para a JabsClient v1.0+ Espero que curtam ;)

### {AutoDuplo}
Descrição: Macro utilizado para trocar de slots rápidamente ,Slots: 3, e 2, e atirar, ou seja, um Auto Tiro " Auto Duplo ".

> $${if(msg);log(&5&l[JabsMacros] &fAuto Tiro &c&lOFF);unset(msg);stop();else;log("&5&l[JabsMacros] &fAuto Tiro  &a&lON");set(msg);do;SLOT(2);WAIT(0ms);KEY(use);WAIT(5ms);SLOT(3);WAIT(0ms);KEY(use);WAIT(0ms);loop;}$$$${if(msg);log( &5&l[JabsMacros] &fAuto Tiro &c&lOFF);unset(msg);stop();else;log(&5&l[JabsMacros] &fAuto Tiro  &a&lON);set(msg);do;SLOT(2);WAIT(0ms);KEY(use);WAIT(5ms);SLOT(3);WAIT(0ms);KEY(use);WAIT(0ms);loop;}$$

### {AutoTriplo}
Descrição: Macro utilizado para trocar de slots rápidamente ,Slots: 4,3,e 2 , e atirar, ou seja, um Auto Tiro, " Auto Triplo ".

> $${if(msg);log("&5&l[JabsMacros] &fAuto Tiro &c&lOFF");unset(msg);stop();else;log("&5&l[JabsMacros] &fAuto Tiro &a&lON");set(msg);do;SLOT(4);KEY(use);WAIT(1t);SLOT(3);KEY(use);WAIT(1t);SLOT(2);KEY(use);loop;}$$

### {AutoQuadruplo}
Descrição: Macro utilizado para trocar de slots rápidamente, Slots: 5,4,3 e 2, e atirar, ou seja, um Auto Tiro, " Auto Quadruplo ".

> $${if(msg);log("&5&l[JabsMacros] &fAuto Tiro &c&lOFF");unset(msg);stop();else;log("&5&l[JabsMacros] &fAuto Tiro &a&lON");set(msg);do;SLOT(4);KEY(use);WAIT(1t);SLOT(5);KEY(use);WAIT(1t);SLOT(3);KEY(use);WAIT(1t);SLOT(2);KEY(use);loop;}$$

### {AutoQuintuplo}
Descrição: Macro utilizado para trocar de slots rápidamente, Slots: 5,4,3,2 e 1, ou seja, um Auto Tiro, " Auto Quintuplo ".

> $${if(msg);log("&5&l[JabsMacros] &fAuto Tiro &c&lOFF");unset(msg);stop();else;log("&5&l[JabsMacros] &fAuto Tiro &a&lON");set(msg);do;SLOT(5);KEY(use);WAIT(1t);SLOT(4);KEY(use);WAIT(1t);SLOT(3);KEY(use);WAIT(1t);SLOT(2);KEY(use);WAIT(1t);SLOT(1);KEY(use);loop;}$$

### {AutoClick} 
Descrição: Macro usado para bater/hitar automaticamente sem precisar ficar clicando no mouse , apenas apertar o botão para começar o processo.

> $${if(autousing);log("&5&l[JabsMacros] &fAutoClick &cParou.");unset(autousing);stop();else;log("&5&l[JabsMacros] &fAutoClick &aComeçou.");set(autousing);do;key(attack);wait(+1T);loop;endif;}$$

### {AutoSoup}
Descrição: A Função deste macro é tomar sopa automaticamente após perder 2 cora e meio.

> $${if(autoeater);log("&5&l[JabsMacros] &f&lAutoSoup &c&lOFF");unset(autoeater);stop();else;log("&5&l[JabsMacros] &f&lAutoSoup &a&lON");set(autoeater);do;if(HEALTH!=20);if(HEALTH<16);pick(282);if(ITEM=282);do(5);key(use);while(ITEM=282);pick(276);endif;endif;endif;loop;endif;}$$

### {AutoRefil}
Descrição: Ao apertar a letra escolhida ele vai fazer descer 4 sopas para sua hotbar.

> $${log("&5&l[JabsMacros] &f&lRe
> Souping...");do(4);gui(inventory);getslot(282,#soup,9);slotclick(%#soup%,l,true);gui(inventory);gui();loop;}$$

### {Logic Invent}
Descrição: Algumas pessoas chamam esse macro de " logic invent ", a função deste macro é que quando você apertar a letra escolhida por você, e abrir o inventário ele vai poder se locomover para qualquer direção , esquerda,direita,para frente, para trás , e pular.

> $${if(invfunc);unset(invfunc);log(&5&l[JabsMacros] &fLogic Invent &c&lOFF);STOP;else;set(invfunc);log(&5&l[JabsMacros] &fLogic Invent &a&lON);endif;do;ifmatches(%GUI%,inventory);if(KEY_W);keydown(forward);else;keyup(forward);endif;if(KEY_S);keydown(back);else;keyup(back);endif;if(KEY_A);keydown(left);else;keyup(left);endif;if(KEY_D);keydown(right);else;keyup(right);endif;if(KEY_SPACE);keydown(jump);else;keyup(jump);endif;endif;loop;}$$

### {Limpar Chat}
Descrição: Ele flooda no seu chat, várias msgs sem argumentos, ou seja, ele vai meio que limpar seu chat, após você apertar a letra escolhida por você. Obs: Lembrando que ele não irá limpar todo seu chat só a metade dele.

> ${if(autousing);unset(autousing);stop();else;log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&4);log(&5&l[JabsMacros] &f&lChat Limpado);do;loop;endif;stop;}$$

### {Anúncio}
Descrição: A Função deste macro é anúnciar oque você quiser , de 18s em 18s.

> $${ achievementget(MrJabs- Macros,399:1);if(macro);unset(macro);log(&5&l[JabsMacros] &4Macro de &f&lanúncio &4desligado);stop;else;log(&5&l[JabsMacros] &aMacro de &f&lanúncio &aligado);set(macro);do(5);}$$/g Sua Mensagem Aqui$${wait(18);loop;endif;}$$


### {AutoSprint}
Descrição: A Função deste macro é que quando iniciar ele , não precise apertar duas vezes a letra " W " , para sprintar , um nome muito conhecido como BetterSprint.

> $${if(sprint);log("&5&l[JabsMacros] &f&lSprint &4&lDesligado");unset(sprint);stop();else;log("&5&l[JabsMacros] &f&lSprint &a&lLigado");set(sprint);do;sprint;endif;loop;}$$

### {AutoDefender}
Descrição: Macro que meio que auto defende, tipo ele meio que vai fazer a mesma função do seu botão direito do mouse, mais vai  ficar segurando, servindo para várias funções como, auto tiro, auto cap, auto defender, eu uso para comer cap essas coisa pq meu mouse está meio estragado.

> $${if(autousing);log(&5&l[JabsMacros] &fAutoDefender &c&lOFF);unset(autousing);stop();else;log(&5&l[JabsMacros] &fAutoDefender &a&lON);set(autousing);do;key(use);wait(0T);loop;endif;}$$

     

### {AutoAçúcar}
Descrição: Macro feito para ser utilizado no sv. Full PvP da RiseMC, arena /dayz, ele é igual um auto soup , mais ele toma o açúcar e não sopa.

> $${if(autoeater);log("&5&l[JabsMacros] &fAuto Açúcar &c&lOff");unset(autoeater);stop();else;log("&5&l[Macro] &fAuto Açúcar &a&l On");set(autoeater);do;if(HEALTH!=20);if(HEALTH<16);pick(353);if(ITEM=353);do(5);key(use);while(ITEM=353);pick(276);endif;endif;endif;loop;endif;}$$

### {GuardarItens}
Descrição: Guarda todos os itens do seu inventário no báu.

> $${achievementget(MrJabs - Macros,322:1);log("");log("&5&l[JabsMacros]&4&l» &f&lGuardando itens no baú&3&l.");log("");wait(1);key(use);wait(3);for(#w,54,89);slotclick(%#w%,l,true);wait(15ms);endif;next;wait(1);gui();log("");log("&5&l[JabsMacros]&4&l»&f&lProcesso encerrado, macro &4&ldesligado&3&l.");log("");}$$

### {AutoClickKillAura}
Descrição: Quando vê um player ele hita sozinho após ativá-lo , diferente de um auto click normal que bate toda hora.

> $${if(auto);unset(auto);LOG("&5&l[JabsMacros] &4&lKill Aura &cparou");stop();else;set(auto);LOG("&5&l[JabsMacros] &4&lKill Aura &acomeçou");PROMPT(&4AperteEnter:");Do;#check = 0;SET(&hit, %HIT%);SET(&target, PLAYER);SET(&amigo,%&amigo%);SET(&acertado,%HITNAME%);IF(&acertado = &amigo);#check = 0;ELSE;#check = 1;EndIf;If(#check = 1);IF(&hit = &target);KEY(attack);WAIT(22ms);wait;loop;(120ms)Endif;EndIf;ELSE;Loop;ENDIF;Loop;}$$

### {Macro De Calcular}
Descrição: Acerta todas as contas , com as operadores " +,-,x,/ " menos as de tipo: 5,1 x 5,4,

> $${prompt(#n1,$$?, Digite o primeiro número:);prompt(&op,$$?, Digite o operador:'+ - / *');``prompt(#n2,$$?, Digite o segundo número: );if(&op = "+");#total = #n1 + #n2;endif;if(&op = "-");#total = #n1 - #n2;endif;if(&op = "/");#total = #n1 / #n2;endif;if(&op = "*");#total = #n1 * #n2;endif;log(" ");log("&4&lO resultado foi: &f&l%#total%");}$$

### {Macro De AutoUP}
Descrição: macro utilizado para puxar seus potes da hotbar sozinhos para o inventário, PS: Para funcionamento adequado deixar um pote dentro de seu inventário para não bugar.

> $${if(autoeater);log("&5&l[JabsMacros]&f&lAuto&5&lUP &f&lDo KinG &c&lOff");unset(autoeater);stop();else;log("&5&l[JabsMacros]&f&lAuto&5&lUP &f&lDo KinG &2&lOn");set(autoeater);do;if(ITEM=281);gui(inventory);getslot(281,#bowl,12);slotclick(%#bowl%,l,true);gui(inventory);gui();keydown(forward);if(HEALTH=0);stop();endif;endif;endif;respawn;loop;endif;}$$(33)$$$${if(autoeater);log("&4&l[Macro] &f&lAuto&5&lUP &f&lDo KinG &c&lOff");unset(autoeater);stop();else;log("&4&l[Macro] &f&lAuto&5&lUP &f&lDo KinG &2&lOn");set(autoeater);do;if(HEALTH!=20);if(HEALTH<16);pick(282);if(ITEM=282);do(5);key(use);while(ITEM=282);pick(276);endif;endif;endif;loop;endif;}$$
                                                           
### {Macro de AutoDefesa}
Descrição: Macro que defende ao abrir o inventário, bom para ser usado com o Logic Invent, PS: ( Precisa estar com uma espada na mão ).

> $${if(macro);unset(macro);log(&5&l[JabsMacros] &f&lAutoDefesa &c&lOff);#1=&6KGD;stop;else;set(macro);log(&5&l[JabsMacros] &f&lAutoDefesa &a&lOn);#2=Macros&4<3;do;ifmatches(%GUI%,Inventory);key(use);else;endif;loop;endif;}$$

### {Macro AutoRefil}
Descrição: Macro que sobe a tigela de sopa e desce a sopa sozinho sem precisar fazer nada além de liga-lo.

> $${if(kgd);log("&5&l[JabsMacros] &4&lAutoRefil &f&lOFF");unset(kgd);stop();else;log("&5&l[JabsMacros] &4&lAutoRefil &a&lON");set(kgd);do;if(HEALTH<2);stop;endif;if(ITEM=0);gui(inventory);getslot(282,#soup,12);slotclick(%#soup%,l,true);gui(inventory);gui();keydown(forward);if(HEALTH=0);stop();endif;endif;endif;loop;endif;}$$

Macros feitos por : Jabs(JonathanBeia).

Espero que curtam e tenham um boa utilização desses codes.

Obs: Se algum macro tiver com defeito, ou coisa assim, favor me falar em pm ou em resposta desse post, para eu poder arrumar.

Obs²: Este tópico inteiro foi tirado da minha página do GitHub e de um outro fórum(obscuro) que eu integro.

Obs³: Esse tópico foi criado por min nos dois fórums e também na minha página do GitHub.


Explicação sobre o tal bug do auto refil: para pessoas que usam esse auto refil que eu compartilhei com vocês, eu recomendo quando você estiver com 1 sopa desliga-lo, por 2 motivos, 1 que caso você estiver sem sopa, ele vai ficar louco e mostrando seu ponteiro na tela do mine pois ele procurar só a sopa para descer essa é a função dele , e como não existe sopa , ele vai estar procurando uma coisa "inexistente" no seu inventário e vai bugar, e 2 pois quando você morre com ele ligado ele tem um bug que não renasce, para coisas assim eu recomendo usar mod de auto respawn, para não bugar e você poder usar normalmente o macro. ;)