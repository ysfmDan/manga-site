#PLATEX:=platex_wrapper.sh
PLATEX:=uplatex
#LATEX2HTML:=/usr/local/latex2html/latex2html
LATEX2HTML:=latex2html
XDVI:=pxdvi 
DVIPS:=dvips
DVIPDFMX:=dvipdfmx 
ifeq ($(FILE),)
FILE:=
endif
WITH_HEADER:=$(shell grep -c '\(document\(class\|style\)\|head.tex\|head1.tex\|preamble\)' $(FILE).tex )
.PHONY: expose
.SUFFIXES:
.SUFFIXES: .pdf .ps  .obj .dvi .gif  .mupad .tex .sed
.PRECIOUS: %.obj %.ps
ifneq ($(WITH_HEADER),0)
TARGET:=$(FILE)
all:: $(TARGET).pdf
preview: $(TARGET).dvi
	$(XDVI)   $(TARGET) 1>/dev/null 2>/dev/null &
else
TARGET:=$(FILE)
all:: this
preview:: preview_this
endif

html:
	#LANG=ja_JP.UTF-8 sh checkkamoku.sh $(TARGET).tex
	#ruby check.rb $(TARGET).tex
	$(LATEX2HTML) -no_math -white $(TARGET).tex
clean: 
	rm -f *~
	rm -f core
	rm -f \#*\#
	rm -f *.bak
	rm -f .??*.bak
	rm -f *.dvi_tmp *.eps_tmp
	rm -f *.beuc
.tex.dvi:: super.bib
	$(PLATEX) $*.tex
	sh -c '! grep -c " Rerun to" $*.log >/dev/null || $(PLATEX) $*.tex'
	echo ac |tr a "\033"
.mupad.gif:
	xmupad $*.mupad 
.gif.obj::
	echo 'please run tgif and make $*.obj' && false
.obj.ps:: 
	tgif -print -ps -color  $*.obj
.dvi.ps::
	$(DVIPS) -f $*.dvi >$*.ps
.dvi.pdf::
	 $(DVIPDFMX)  $*.dvi
#.ps.pdf::
#	ps2pdf $*.ps
%.eps: %.ps %.ptex %.sed 
	$(PLATEX) $*.ptex; mv -f $*.dvi $*.dvi_tmp
	$(DVIPS) -f -E $*.dvi_tmp >$*.eps_tmp
	rm -f $*.dvi_tmp
	sed -f $*.sed $*.eps_tmp >$*.eps
	rm -f $*.eps_tmp
psview: $(TARGET).ps
	gv -antialias  $(TARGET) 1>/dev/null 2>/dev/null &
expose:
	cp -f $(TARGET).tex expose/
	cp -f $(TARGET).aux expose/
	cp -f $(TARGET).dvi expose/
	chmod a+r expose/*.dvi
	make -C expose html
print: $(TARGET).dvi
	lpr $(TARGET).dvi

$(TARGET).dvi: $(EPSFILES)
$(TARGET).ps: $(TARGET).dvi
$(TARGET).ps.gz:$(TARGET).ps
	gzip -c -9 $(TARGET).ps >$(TARGET).ps.gz  2>/dev/null &
this:
this: temp/temp_$(FILE).dvi
temp/temp_$(FILE).dvi: $(FILE).tex skel.tex
	sed -e 's/FILENAME/$(FILE)/g' skel.tex >temp/temp_$(FILE).tex
	cd temp && $(PLATEX) temp_$(FILE).tex
preview_this:this
	$(XDVI) temp/temp_$(FILE) 1>prev1 2>prev2 & true

rsync:
	make -C .. rsync

define MAKEtotal
  for file in galois??.tex
  do
    FILE=$${file%.tex} make
    echo $${FILE}
  done
  gs -q -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -sOutputFile=total.pdf\
 galois*.pdf
 addpage.py total.pdf total1.pdf
endef
export MAKEtotal
total:
	rm -f total.pdf
	make total.pdf
total.pdf:
	echo "$${MAKEtotal}" | $(SHELL)
